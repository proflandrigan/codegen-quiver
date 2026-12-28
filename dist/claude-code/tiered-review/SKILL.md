---
name: tiered-review
description: Iteratively reviews a PR, branch or working-tree diff and fixes what it finds, round after round, until only minor or nit findings remain — committing and pushing each round. The strong model scopes the review, verifies and grades every finding, writes fix blueprints and runs all validation; cheaper in-tool subagents (one model tier down) do the read-only review sweeps and the file edits. Use when the user asks to "iterate on", "review and fix until clean", or "keep reviewing" a PR or change set while conserving the top-tier model's budget.
---

# Tiered Review: Review High, Fix Cheap, Loop Until Clean

You run on the host's **strongest model** and own the loop: scoping, judging,
grading, planning fixes, validating, committing. **Cheaper subagents** (one
tier below you) do the bulk reading and the mechanical editing. You never let
a cheap model decide what counts as a real finding, how severe it is, or
whether a fix is correct.

Each **round** is: review → verify and grade → fix → validate → commit and
push. Rounds repeat until a round finds nothing above `minor`.

---

## Phase 0 — Resolve the target (no questions unless blocked)

The argument says what to review. Resolve it without asking when you can:

| Argument | Target | Base |
|---|---|---|
| PR number or URL | the PR's head branch (`gh pr view <n> --json headRefName,baseRefName,body,files`) | PR base |
| Branch name | that branch | repo default branch |
| Nothing | current branch if it has commits ahead of the default branch, else the uncommitted diff | default branch / `HEAD` |

Then, before round 1:

1. **Check out the target.** If it is a PR and you are not on its head
   branch, check it out (`gh pr checkout <n>`). If the working tree has
   unrelated uncommitted changes, leave them alone and never stage them; if
   they touch files in the diff, stop and ask.
2. **Read the intent.** PR title and body, linked issue, commit messages. The
   review judges the change against what it claims to do.
3. **Find the validation commands.** Read `CLAUDE.md` / `AGENTS.md` /
   `CONTRIBUTING.md` / `package.json` / `Makefile` for the test, build, lint
   and typecheck commands. Run them once now to get a **baseline**: failures
   that exist before you touch anything are pre-existing, not yours to chase
   (report them, don't fix them unless the PR caused them).
4. **Create the run ledger** at
   `.agent-plans/tiered-review/<UTC-timestamp>/ledger.md` (add
   `.agent-plans/` to `.git/info/exclude` if it is not ignored). The ledger
   lists every finding ever raised with its id, severity, verdict
   (`fixed`, `dismissed: <reason>`, `deferred: nit`) and round. It is
   ephemeral: delete it at the end unless the user asks to keep it.

Tell the user in one line what you are reviewing, against which base, and
the cap (default **5 rounds**; the user can set another).

---

## Severity rubric (you apply it, not the subagents)

- **blocker**: wrong behaviour, data loss, security hole, broken build or
  tests, a contract the PR claims but does not deliver, lost content in a
  refactor or move.
- **major**: a real bug on a plausible path, a missed caller or reference the
  change should have updated, a regression in a documented workflow, a test
  that does not test what it claims.
- **minor**: inconsistency or gap with low user impact, missing edge-case test,
  wording that could mislead but is not wrong.
- **nit**: style, naming, phrasing, a pre-existing issue the PR did not touch.

**Stop condition:** a round whose verified findings are all `minor` or `nit`
(or empty). Fix cheap minors in that same final round if they are one-line and
safe; otherwise list them. Never loop to chase nits.

Pre-existing problems the PR did not introduce or worsen are at most `nit`,
whatever their absolute severity; report them separately.

---

## Round N — Step 1: Scope and dispatch review sweeps

1. Get the cumulative diff against the base (`git diff <base>...HEAD`, plus
   uncommitted changes if the target is the working tree). In rounds ≥ 2, also
   note what the last round changed: those lines get a fresh look.
2. **Slice the review.** Split it into a few independent slices by concern,
   not just by file. Good slices:
   - per changed module or file group;
   - **completeness**: for moves, renames and splits, check nothing was lost
     (you can do this one mechanically yourself, e.g. a line-set diff of old vs
     new, which is cheap and decisive);
   - **callers and references**: everything outside the diff that names a
     changed symbol, path, section heading or config key;
   - **tests vs claims**: do the tests check what the PR body says;
   - **build/packaging**: do generated outputs, manifests and docs still match.
   One slice per subagent. Small diffs may need only one or two slices.
3. **Spawn the review subagents in parallel** (they are read-only, so
   parallel is safe), on the tier below yours (see *Choosing the tier*). Each
   prompt contains: the PR intent, the slice's exact scope (paths, symbols,
   commands to run that are read-only), the ledger's `dismissed` and `fixed`
   entries ("do not re-raise these"), and this output contract:

   ```
   For each finding: file:line, what is wrong, a concrete failure scenario
   (input/state -> wrong result), and the evidence you saw (quote the lines or
   the command output). No speculation without evidence. No style comments.
   Do not edit files. Return "none" if you find nothing.
   ```

   Do not tell the subagent the severity rubric; you grade.

## Step 2: Verify and grade (you only)

For every returned finding:

1. **Verify it yourself**: open the cited lines, run the read-only check,
   trace the caller. A finding without reproducible evidence is dismissed.
2. **Dedupe** against the ledger and against other slices.
3. **Grade** it with the rubric. Record it in the ledger.
4. Add anything you noticed yourself while verifying. You are a reviewer
   too, not only a judge.

Post a short round summary in chat: counts by severity, one line per
blocker/major. If nothing is above `minor`, go to **Wrap-up**.

**Oscillation guard:** if a finding re-appears that the ledger marks `fixed`,
your earlier fix was wrong or incomplete. Fix it yourself this time, don't
re-delegate it. If the same file keeps flipping between two states, stop and
ask the user.

## Step 3: Fix blueprints and dispatch

Group the blocker/major findings (plus any cheap, safe minors) into **fix
tasks**: one logical concern per task, usually one finding, sometimes two that
touch the same lines. For each task write a blueprint to
`.agent-plans/tiered-review/<run>/round-<N>__<slug>.md` containing:

- **Finding(s)** with your verified evidence.
- **The exact change**: target file(s), line ranges, the edit to make, the
  pattern to mirror (quote it). Be more explicit than feels necessary.
- **Acceptance check**: the test or command you will run, and what it should
  show.
- **Out of scope**: what not to touch. No drive-by refactors, no reformatting.

Dispatch **one subagent per task**, edit-only, on the tier below yours. Run
tasks **sequentially** by default; tasks whose file sets are disjoint may run
in parallel. Do it yourself instead of delegating when the fix is a
one-liner you already know exactly, or when it is subtle (security, tricky
control flow, a fix that failed once already).

After each subagent:

1. `git diff` the task's files. Revert anything outside the declared scope.
2. Read the change for hallucinated imports or paths, dropped handling,
   pattern drift and over-reach.
3. Run the blueprint's acceptance check.
4. If it fails: re-issue one corrective mini-blueprint, or fix it yourself.
   Only escalate to the user if you cannot resolve it.
5. Mark the finding `fixed` in the ledger; delete the blueprint.

Subagents never run tests, builds, git, or anything that mutates the
environment. You do.

## Step 4: Validate

Run the full validation suite from Phase 0. Compare against the baseline:
new failures are yours to fix within this round (back to Step 3), never by
weakening or skipping tests. If the project has generated outputs (builds,
codegen), rebuild and spot-check that your fixes reach them.

## Step 5: Commit and push the round

- Stage only the files this round changed (no `git add -A` / `.`).
- One commit per round, following the repo's commit style, for example
  `fix(<scope>): <what> (review round N)`, with a body listing the fixes.
  Add the session's required attribution trailer if there is one.
- Push to the target branch. Never force-push, never `--no-verify`, never
  merge, never push to the default branch: if the target is the default branch
  or detached `HEAD`, commit nothing and report the fixes as uncommitted.
- If the target is the working-tree diff (no branch work to push), skip
  commit and push and say so.

Then start round N+1 at Step 1. Stop at the round cap even if blockers
remain, and report them.

---

## Wrap-up

When the stop condition is met (or the cap is hit):

1. Final summary in chat:
   - rounds run, commits pushed (short SHAs);
   - per round: what was found and fixed, one line each;
   - **remaining**: the minor and nit findings you chose not to fix, each with
     `file:line`, so the user can decide;
   - pre-existing issues found, separately;
   - final validation results (counts, not logs);
   - anything you could not verify (for example, live behaviour no test
     covers).
2. If the target is a PR and the description lists what the PR does, offer
   to append a line for the review-round fixes, or do it if the user already
   asked for PR upkeep. Never post review comments unless asked.
3. Delete the run directory under `.agent-plans/tiered-review/` unless the
   user asked to keep the ledger.

---

## Choosing the tier

Delegate to the tier **directly below your own** (top tier → mid tier,
mid tier → light tier). On Claude Code, use the Agent/Task tool with a
general-purpose subagent and an explicit `model` override.

- **Review sweeps** over large or subtle code: mid tier even if you could
  drop lower; a weak sweep misses things you then never see.
- **Mechanical fixes** (a reference update, a renamed path, a doc line): you
  may drop to the cheapest tier.
- **Subtle fixes**: do them yourself.

Never delegate to a tier above your own. Never delegate grading, the stop
decision, validation or git.
