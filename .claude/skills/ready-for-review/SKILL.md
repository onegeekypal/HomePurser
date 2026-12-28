---
name: ready-for-review
description: Check a HomePurser PR against its Linear story before marking it ready for review, or reconcile the story after the PR is merged or closed without merging. Use when preparing review handoff, completing a story, or handling an abandoned PR.
---

# Ready for review

Keep a GitHub PR and its Linear story consistent. Follow the "Project board (Linear)" section of HomePurser's CLAUDE.md: one PR per issue labeled `story`, no sub-issues unless the user asked (work is noted in the story), and multiple stories/PRs allowed per Linear project. An epic may parent multiple stories when the user requests it; do not create epics automatically.

Use the supplied story key or PR URL to resolve both records. If no target is given, inspect the current branch and its PR. Retrieve the current PR state, then with `get_issue`, `list_issues` (`parentId`) and `list_comments` the story description and acceptance checkboxes, sub-issues, project, and link attachments. Follow pagination. If the target remains ambiguous, ask for the story key or PR URL before changing records.

Choose the relevant workflow below from the request and actual PR state. Do not merge, close, reopen or publish a PR merely to satisfy this checklist. A review-only request produces findings; mutate GitHub or Linear only within the user's authorized task. Respect the project's build/test policy and existing permissions.

## Ready for review

Assess each entry as passed, blocked, or not verified, with concise evidence:

- [ ] The actual diff matches the story's scope. Deferred or added work is noted in the story description (a separate item only as CLAUDE.md's "Keep the board small" allows), and changed requirements are reflected there.
- [ ] Each acceptance criterion is addressed by the implementation. Check a box only when its required evidence exists; implementation alone does not prove a runtime criterion.
- [ ] The story's estimate still matches the agreed scope, or uncertainty is explicitly reported. The team uses T-shirt sizes (S, M, L, XL). Follow CLAUDE.md for size guidance and tool limitations; preserve explicit user estimates and do not invent hours or deadlines. Review readiness does not authorize bulk-estimating sub-issues.
- [ ] The story notes the work done. Any existing sub-issues reflect their actual progress; do not create new ones or mark them Done just to make the checklist pass.
- [ ] Verification is accurately reported: checks performed and results, failed checks, and checks not run. Distinguish observed behavior from assumptions. Passing CI does not prove every acceptance criterion. Do not run builds/tests/lint when project policy requires a user request that has not been given.
- [ ] The handoff lists any manual checks for the maintainer and identifies checks that have not run. Record acceptance on the existing story.
- [ ] The GitHub integration shows the PR on the story (`get_issue`). If it doesn't, fix the title or description; add it with `save_issue` `links` only if that fails, and say so.
- [ ] The PR title and branch identify the parent story according to project conventions, the PR description says `Fixes HP-n` if merging should move the story to Verification (`Part of HP-n` for incremental work), and the story belongs to the intended Linear project. For existing shared branches, preserve the project's exception against renaming or rewriting history solely for naming compliance.

Keep the story open while the PR awaits review or merge. Use In Review from the moment the PR is opened (a draft too) while review or feedback is pending; return to In Progress when actively implementing requested changes. Resolve status names with `list_issue_statuses`. If In Review is unexpectedly unavailable, report it and keep In Progress; do not create a new state automatically. Mark a draft PR ready only when requested or authorized by the current task and no readiness blockers remain. Report missing verification explicitly; do not call the PR fully verified when checks were skipped. If the user accepts proceeding with a verification gap, record that decision and the gap in the handoff.

## Verify a story after merge

1. Verify GitHub reports the PR as merged, and obtain its URL and merge commit when available. A closed PR is not necessarily merged.
2. Reconcile every acceptance checkbox with actual evidence, every required child item's status, verification results and omissions, and the story's PR attachment. Update inaccurate records only from evidence. Explain unresolved gaps rather than checking boxes or closing children automatically.
3. Read back the story state. A merged PR with `Fixes HP-n` should move the story to Verification. Report remaining criteria and any verification gaps. Defer scope only when the maintainer has agreed and the story records the change.
4. Record the actual checks and results on the story. Move it to Done only when the maintainer confirms verification and acceptance.

Completing one story does not complete its Linear project or an optional epic. Leave those open until all their agreed required work is finished.

## Handle a PR closed without merging

- Verify the PR is closed and unmerged. Record its URL and the reason on the story. Derive the reason from explicit user direction or PR discussion; if unknown, say it is unknown rather than inventing one.
- Return the story to Todo when work will resume. Move it to Canceled when the work is explicitly dropped. If intent is unknown, ask whether to resume or drop it and leave the story open pending the answer.
- Preserve the PR attachment and useful history. Reconcile acceptance boxes and children with actual evidence; closing a PR does not automatically complete or cancel every child. Leave shared project/epic statuses alone.
- Read back any state changes. Reuse an existing lifecycle comment when appropriate rather than posting repeated identical updates.

## Handoff and failures

Report the story key, PR link and current state, checklist blockers or verification gaps, and changes actually made. If a tool fails, inspect current state before retrying; stop after a failed retry and report the remaining sync work. Keep unaffected checks moving, but do not claim readiness, attachment creation or story completion when required evidence is unavailable.
