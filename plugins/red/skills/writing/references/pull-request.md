# Pull request descriptions

The PR description is a permanent record in version history (on squash-merge it *becomes* the commit body). Treat it as a first-class artifact.

## What a good PR description contains
1. **First line: a short, complete-sentence summary in imperative mood** of what the PR does — "Delete the FizzBuzz RPC and replace it with the new system," not "Deleting…" or a fragment. On squash-merge this becomes the commit subject, so the ~50-char discipline carries over.
2. **Blank line, then a body: what and why.** Summarize the major changes so a reviewer gets the gist without reading the whole diff; give the motivation, the approach, and the reasoning. **Note any shortcomings of the approach** (Google asks for this explicitly).
3. **Context** — bug numbers, design-doc links, benchmarks, prior discussion.
4. **How to test / verify** — repro and verification steps.
5. **Screenshots / recordings** for any UI-visible change.
6. **Reviewer guidance** — for large diffs, suggest a file-review order; say what kind of feedback you want.
7. **Link issues** with auto-close keywords (below).
8. **Review your own description** after code churn — make sure it still matches the diff.

Bad descriptions (Google's anti-examples): "Fix bug," "Fix build," "Add patch," "Moving code from A to B" — no context, useless in history.

## Keep PRs small and single-purpose
One self-contained change that does one thing, with its tests, leaving the system working after merge. Small PRs are reviewed faster and more thoroughly, carry fewer bugs, conflict less, and roll back easily. Rough sizing (Google): ~100 lines is reasonable, ~1000 is usually too large — but file count matters. Exceptions: whole-file deletions and mechanical refactors.

## Linking issues (GitHub)
Keyword + issue reference in the description auto-closes the issue on merge. Keywords: `close/closes/closed`, `fix/fixes/fixed`, `resolve/resolves/resolved`. Syntax: `Closes #10`, `Fixes org/repo#100`. **Only fires when the PR targets the default branch.** For a link without closing, reference without a keyword: `Related to #10`.

## Don't hard-wrap
Unlike commit messages, PR descriptions render as Markdown in a browser — **do not** wrap at 72 characters; let Markdown reflow.

## Skeleton
```markdown
## Summary
<One imperative sentence: what this PR does and why, at a glance.>

## Why / Context
<The problem or motivation. Link the tracking issue / design doc.
 Note any tradeoffs or shortcomings of the chosen approach.>

## What changed
<The major changes, so a reviewer gets the gist without the full diff.>

## How to test
<Steps to verify; commands; expected result.>

## Screenshots
<Before/after for any UI change.>

## Notes for reviewers
<File-review order for large diffs; kind of feedback wanted.>

Closes #<issue>
```

## Sources
- Google eng-practices, "Writing good CL descriptions" — https://google.github.io/eng-practices/review/developer/cl-descriptions.html
- Google eng-practices, "Small CLs" — https://google.github.io/eng-practices/review/developer/small-cls.html
- GitHub Docs, "Helping others review your changes" — https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes
- GitHub Docs, "Linking a pull request to an issue" — https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue
