---
name: event-review
description: Review the current branch before it is merged or pushed to main, which auto-deploys to production. Use when asked to review the branch, check before merging, or confirm it is ready to deploy.
---

# Pre-deploy Event Review

1. Collect every change relative to `origin/main`: commits, uncommitted edits, and untracked files.
2. Review the changed `.astro` and `.css` files against `.claude/rules/css.md` and `.claude/rules/a11y.md`. Read the rules and the files in full; compute contrast ratios from the palette values instead of estimating them.
3. Flag any change that can alter a past event: edits under another event's directory, or to `src/layouts/`, `src/styles/`, `src/components/`, `astro.config.mjs`, or dependencies. For the shared ones, compare the build output of past events before and after.
4. Flag leftover placeholder content, and dates or weekdays that contradict each other.
5. Run `pnpm run check` and `pnpm run build`. Both are needed, because the build does not type-check.

Report the findings with `file:line`, separating what must be fixed before merging from suggestions, and finish with a clear verdict on whether the branch is ready. Don't apply fixes unless asked.
