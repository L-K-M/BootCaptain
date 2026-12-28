# BootCaptain agent and contributor notes

BootCaptain is a macOS startup-item auditor. It inventories startup mechanisms,
keeps configured/registered/authorized/loaded/running state separate, attributes
items to products, and explains the evidence behind startup failures.

Read these before changing behavior:

1. [PLAN.md](PLAN.md) is the architecture and product contract.
2. [EVIDENCE.md](EVIDENCE.md) records load-bearing claims and required hardware validation.
3. [README.md](README.md) states what the current prototype actually does.
4. [CICD.md](CICD.md) documents build and release automation.

## Current status

- This is a research prototype, not a supported release.
- The portable `BootCaptainCore`, `BootCaptainKit`, and CLI build with SwiftPM.
- The SwiftUI app and embedded privileged helper are generated from `project.yml` with XcodeGen.
- Privileged mutation is limited to the reversible Clean Up vault move/restore,
  performed by the admin-approved helper with durable prepared/committed
  journaling. The launchd and cron state mutations remain disabled — see
  `ActionRequest.Operation.isEnabledInCurrentBuild`. No mechanism has passed the
  full Phase-0 hardware, interruption, authorization, journal, and recovery
  matrix, so even the enabled move/restore path still needs on-device validation.
- Read-only use must not register the helper or install persistent components;
  the helper is registered only on the first privileged Clean Up action.
- The Clean Up undo list and completed-item set are in-memory and session
  scoped. The vault retains every moved file (nothing is deleted), but the
  in-app Undo history is not rebuilt from the journal after an app relaunch;
  reconstructing it on launch is a follow-up, not part of the current scope.

## Build and verify

```sh
swift build
swift test
swift run bootcaptain coverage

scripts/generate-project.sh   # macOS: icons + XcodeGen
scripts/verify.sh             # macOS CI gate
scripts/build.sh              # Release app -> dist/BootCaptain.app
scripts/build.sh --install    # install verified app in /Applications; no helper registration
scripts/build.sh --check      # resolved local build configuration
```

Do not run the CLI with `sudo`. Root is not Full Disk Access, changes the user
and launchd domains being inspected, and does not model the signed app/helper
permission boundary.

## Architecture invariants

- Unknown state is not false state. Collector or parser failure is a visible coverage gap.
- BTM authorization and launchd override are independent axes.
- State identity includes the launchd domain/session; a label alone is not unique.
- Missing log or crash evidence never proves an item did not execute.
- Attribution conflicts, unknown provenance, managed items, and Apple code fail closed.
- Private or undocumented schemas may inform display, never authorize mutation.
- `project.yml` is authoritative. Never hand-edit the generated `BootCaptain.xcodeproj`.
- The app and helper mutually authenticate with exact bundle ID and Team ID requirements.
  Missing signing identity or requirement setup must terminate the connection.
- The helper distrusts the app. Typed input still requires independent authorization,
  target reconstruction, signature/management checks, and race-safe descriptor traversal.
- A mutation is not qualified until durable prepared/committed journaling, postcondition
  verification, idempotent recovery, and the complete hardware matrix pass.

## Safety rules

- Never run mutating `launchctl`, `crontab`, `sfltool resetbtm`, helper registration,
  signing, or notarization commands merely to test a change on the user's machine.
- Never enable `SafetyPolicy.isMechanismQualified` because unit tests pass. Qualification
  requires recorded hardware evidence in `EVIDENCE.md` and explicit owner approval.
- Do not add shell-fragment or arbitrary-path XPC operations.
- Do not weaken app/helper requirements, entitlements, or helper validation for local convenience.
- Do not claim support for a macOS release without a recorded clean/upgrade fixture.
- Do not read, upload, or commit raw BTM stores, logs, crash reports, crontabs, exports,
  `.build` content, signing material, or private hardware fixtures.

Changes to `Helper/`, `Sources/BootCaptainKit/XPC/`, `ActionRunner`,
`SafetyPolicy`, entitlements, signing, or release automation require focused
human security review even when CI and GLM review are green.

## Versioning and releases

`project.yml` is the build version source. `Sources/BootCaptainCore/Info.swift`
must match it; app and helper plists consume `MARKETING_VERSION` and
`CURRENT_PROJECT_VERSION` from Xcode.

Cut releases only with:

```sh
scripts/release.sh X.Y.Z --push
```

The command increments the build number, synchronizes versions, commits, and
tags. Release CI is signed-only and publishes a draft prerelease. Never create a
`v*` tag by hand or publish an ad-hoc build: helper authentication requires a
real Apple Team ID.

## Repository automation

- `ci.yml` runs the portable suite. Its macOS app/helper build runs for
  releases and by hand.
- `release.yml` re-runs CI, signs inside-out, notarizes, staples, verifies, and checksums.
- `zai-code-review.yml` reviews same-repository non-draft PRs when `ZAI_API_KEY` exists.
- Dependabot checks GitHub Actions and Swift packages weekly.

Automated review is advisory. It never replaces human review of privileged or
security-sensitive code.

## Mac checks on GitHub

GitHub has few Mac machines, so its Mac jobs run only for releases and when
started by hand: `gh workflow run ci.yml --ref <branch>`. On pull requests
they are skipped. After changing code that only a Mac can build, run the build
and the tests on a Mac before merging, or start the job by hand and wait for
it.

<!-- shared-rules:start -->

## Working practices

- Follow explicit task instructions over the default workflow below.
- Writing the code is not finishing the task. A task is finished when
  its changes are merged to main through a PR that passed CI and review,
  or when the user explicitly accepts a different end state.
- Start every task on current code. Fetch first, then cut the task
  branch from origin/main — never from a stale local branch or an old
  checkout. To continue existing work, rebase or merge the latest
  origin/main into it before editing. Never overwrite existing work to
  update.
- Resolve ambiguity before making consequential changes. State low-risk
  assumptions; ask when scope, safety, or expected behavior is unclear.
- Keep changes focused. Do not modify unrelated code, formatting, or comments.
- Prefer surgical edits over whole-file rewrites when the result is equivalent.
- Stage only intended files. Inspect the diff before committing.

## Communication

- Be concise, factual, and direct. Preserve necessary context and uncertainty.
- Avoid praise, motivational filler, emojis, and em dashes in new prose.
- Address the reader directly in user-facing copy.
- Report what was verified and what remains unverified. Never imply that an
  unavailable check passed.

## Code design

- Prefer early returns and shallow nesting. Separate logical blocks with
  blank lines.
- Use descriptive constants or enums for meaningful or repeated values.
  Use existing standard definitions for protocol/specification constants.
  Keep obvious, one-off values inline.
- Use enums for behavioral modes that would otherwise require ambiguous
  boolean arguments.
- Default members to private. Widen visibility only for required consumers,
  and review the change as an API design decision.
- Follow the repository's declared dependency boundaries. UI and controllers
  must use application services rather than directly accessing databases,
  subprocesses, sockets, or other low-level mechanisms.
- Encapsulate low-level mechanics behind domain-oriented interfaces.
- Reuse genuinely shared logic. Avoid speculative abstractions and layers
  that only forward calls.
- Prefer pure functions for business rules and immutable data where practical.
  Isolate side effects; document non-obvious state ownership or synchronization.
- Explain non-obvious intent, constraints, and tradeoffs in comments.
  Do not narrate obvious code. Add examples or diagrams when they clarify it.

## Validation and errors

- Validate untrusted input at entry points. Where practical, represent valid
  states in types and enforce persistent invariants in database schemas.
- Represent absence and failure explicitly.
- Use assertions for internal programming invariants, not external-input
  validation or required runtime error handling.
- Prefer explicit, actionable errors over silent failure or undocumented
  fallback. Document intentional recovery behavior.
- Never report a skipped or failed operation as successful.

## Bug fixes

1. Identify the root cause and define an observable success criterion.
2. Add a regression test and observe the relevant failure before fixing it.
3. Implement the fix and observe the test passing.
4. Check surrounding behavior for regressions and architectural consistency.

If an automated regression test is impractical, document the reproduction
and verification procedure. State any inability to reproduce the failure.

## Verification

- Run relevant tests and lint after changes.
- Choose coverage by affected behavior and risk, not patch size.
- Use integration or end-to-end tests for critical workflows and boundaries;
  test isolated business rules at the lowest effective level.
- Run broader suites for cross-cutting or high-risk changes, and the full
  required release checks before releasing.
- Validate the requested command, options, platform, and configuration.
  Unrelated green CI is not proof that the reported problem is fixed.
- Recheck after the final edit. Distinguish local checks from CI results.

## Commit messages

- Use a capitalized, imperative subject without a final period.
- Target 50 characters; never exceed 72.
- Separate the subject and body with one blank line.
- Wrap body text at 72 characters.
- Explain what changed and why. Leave implementation mechanics to the code.

## Implementation and review

Unless explicitly instructed otherwise:

1. Work on a focused branch cut from the latest origin/main and open a PR
   against main before reporting the task as done.
2. Inspect CI results and completed review feedback for the latest commit.
   A successful reviewer job does not mean the review found no problems.
3. Address important findings or explain why they do not apply. Handle minor
   findings according to the stopping rules below.
4. Evaluate each fix in the surrounding project, add regression coverage,
   and rerun affected checks before pushing.
5. Repeat until a stopping criterion is met.
6. Merge without asking again once the stopping criterion is met, required
   checks pass on the latest commit, and no unresolved blockers or required
   human review requests remain.

### Reviewer context limits

The automated PR reviewer does not see the user's original prompt or
conversation. It may suggest changes that go against or beyond what the
user asked for. Do not implement such suggestions. Note each conflict and
report it to the user at the end of the thread.

### Automated review stopping rules

Judge findings by verified impact, not the reviewer's severity label.
Important findings concern correctness, security, data loss, broken builds,
or materially degraded behavior/performance.

Track completed review rounds and consecutive rounds without important
findings. Reruns of the same revision and integration failures do not count.

- No applicable actionable feedback: finish immediately.
- First minor-only round: optionally fix worthwhile, low-risk findings.
  Do not manufacture another push merely to obtain another review.
- Two consecutive rounds without important findings: stop responding to
  automated nitpicks, even if actionable minor suggestions remain.
  Defer worthwhile leftovers rather than continuing the cycle.
- A confirmed important finding resets the minor-only streak. Address it
  and verify the fix before continuing.

After ten completed rounds, enter stabilization:

- Stop optional cleanup, refactoring, and nitpick fixes.
- One completed review without confirmed important findings is sufficient
  to finish, even if minor suggestions remain.
- Continue only for confirmed important defects. If resolving them stalls,
  report the blockers rather than continuing indefinitely.

These limits end optional automated-feedback work. They do not waive
confirmed blockers, unresolved human review requests, or required checks.

### Reviewer integration failures

After two consecutive reviewer-integration failures, stop and report the
review gap. Do not treat failures as approval. An explicit user instruction
may waive review; report that waiver rather than claiming review passed.

## Ending a task

- A task ends with its changes merged to main — not with code written,
  and not with a PR merely opened. An open PR is work in progress:
  monitor CI on the latest commit, address review findings per the
  stopping rules, and merge once the criteria are met.
- Never finish with uncommitted changes or unpushed commits in the
  worktree. Commit, push, and open or update the PR first.
- If a step is impossible (missing push access, CI failure, reviewer
  outage), report the exact blocker instead. Never present unreviewed or
  unmerged work as finished.
- Before finishing, confirm: the requested behavior is implemented
  without unrelated changes; relevant checks pass on the latest code;
  important review findings are addressed or rejected with reasons;
  deferred suggestions, remaining risks, and validation gaps are
  disclosed.
- The final response states where the work stands: branch, PR, CI
  status, review rounds completed, and whether it is merged.

<!-- shared-rules:end -->
