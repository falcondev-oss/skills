---
name: implement-pr
description: Deliver a change as a green, merge-ready pull request. Always use when the user says "merge ready", regardless of context.
---

# Implement PR

Own the change through a green, merge-ready PR — completion is the merge-ready PR, not the finished code.

## 1. Prepare

Assign any linked ticket to yourself (or mark it in progress) and run `git fetch origin <base>` so you start from the current base.

## 2. Implement

Implement the requested changes. If the change touches a UI surface or a user flow, verify every affected state in a browser, simulator, or emulator. Capture a screenshot of each changed state and a video of each changed flow, interaction, or animation. The PR needs this media (see `$file-pr`). After a review or CI fix that changes the UI, capture again.

## 3. Verify

Run the full test, typecheck, lint, and build checks for the affected packages (including suites any aggregate check script omits) and note the results for the PR. After review or CI fixes, re-run only the affected checks.

## 4. Review cold

Commit the change and fetch `origin/<base>` again so the review diff is pinned to the current base and excludes lockfiles and generated files. Leave the checkout untouched until all reviewers in a round finish.

Dispatch fresh background subagents with the diff and a neutral brief of what changed and why (no self-assessment). Give `$spec-review` the linked tickets or original request verbatim.

- **Light** (small non-behavioral changes: dead code, renames, config, copy, docs): `$bug-review` only.
- **Full** (any behavior, schema, security, persisted data, concurrency, or public-interface change): `$bug-review`, `$spec-review`, and `$simplicity-review`.

Treat findings as hypotheses: verify each against the code and requirements, fix valid in-scope findings (defects in lines you added are always in scope), and re-run affected checks. Re-dispatch only reviewers whose findings drove a fix, with the fix diff and your verdicts on their prior findings, until clean or capped: `$bug-review` and `$spec-review` max 3 rounds (5 for security findings), `$simplicity-review` 1 round.

## 5. File and babysit the PR

Push the branch, open the PR with `$file-pr`, and monitor it with `$babysit-pr` until required CI and review automation are green. Re-verify anything a review fix touches. Before you finish, confirm the PR body shows the screenshots and videos of every UI change. Finish when merge-ready (or externally blocked) and print the PR URL.

**Full send.** Only when triggered with "full send", squash-merge the PR once all checks (required or not) are green, no review thread is unresolved or requesting changes, and every review finding has a verdict. If merging is blocked (branch protection, merge queue, missing approval), report why and leave it open.
