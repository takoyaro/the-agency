# Commit messages

Two canons. Pick **one convention per repo** — mixing is the worst outcome. Match whatever the repo's existing history already uses.

## Canon A — Chris Beams / tpope seven rules (freeform prose)
1. **Separate subject from body with a blank line.** Everything up to the first blank line is the title, used across Git tooling.
2. **Subject ≤ 50 characters** (soft cap; 72 is the hard ceiling).
3. **Capitalize the subject.**
4. **No period at the end of the subject.**
5. **Imperative mood** — "Fix bug," not "Fixed"/"Fixes." Test: "If applied, this commit will ___."
6. **Wrap the body at 72 characters** (Git doesn't wrap; it indents).
7. **Body explains what and why, not how** — the diff already shows how. Capture the problem, motivation, and why this approach.

**Skeleton (freeform):**
```
Summarize change in ~50 chars, imperative, capitalized, no period

Explain WHY this change is needed and WHAT problem it solves — not how.
Wrap at 72 characters. Include context, constraints, consequences a
future reader will lack.

- Bullets are fine
- Reference decisions where relevant

Refs: #123
```

## Canon B — Conventional Commits v1.0.0 (machine-parseable)
Structured grammar on the subject line so tooling can drive changelogs and semver bumps.
```
<type>[optional scope][optional !]: <description>

[optional body]

[optional footer(s)]
```
- Prefix is **required**: a type (noun), optional `(scope)`, optional `!`, then `: ` + description.
- `feat` MUST be used for a feature; `fix` MUST be used for a bug fix.
- Type vocabulary: `feat`, `fix`, `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test` (also `revert`).
- **Breaking change:** a `BREAKING CHANGE:` footer, or `!` before the `:`.
- **Semver mapping:** `fix` → PATCH, `feat` → MINOR, `BREAKING CHANGE`/`!` → MAJOR (regardless of type).
- Footers use `Token: value` (git-trailer form).

**Examples:**
```
feat(lang): add Polish language
```
```
fix: prevent racing of requests

Introduce a request id and a reference to the latest request.

Refs: #123
```
```
feat!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.
```

## The tension between the two canons
They **conflict** on the first character (capitalized prose subject vs. lowercase `type:` token) and on whether the subject carries a structured prefix. They **agree** on: imperative mood, short subject, blank line before body, body explains *why*. Practical reconciliation: adopt Conventional Commits for the subject grammar, keep Beams's rules for the body. Note the `type(scope):` prefix eats into the 50-char budget.

## Sources
- Chris Beams, "How to Write a Git Commit Message" — https://chris.beams.io/posts/git-commit/
- Tim Pope (tbaggery) — https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
- Conventional Commits v1.0.0 — https://www.conventionalcommits.org/en/v1.0.0/
