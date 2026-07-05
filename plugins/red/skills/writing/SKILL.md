---
name: writing
description: Format standards and an anti-AI-slop reference for writing and editing documents — READMEs, changelogs, commit messages, PR descriptions, release notes, and general prose or docs. Use when drafting or editing any of these, or when asked to make writing clear and honest. Supplies the standard for each document type (Keep a Changelog, Semantic Versioning, Conventional Commits, Beams's commit rules, Standard Readme, Divio doc types) and a full slop-detection edit pass on demand. It supplies standards and checks — it does not set the voice.
when_to_use: Triggers on "write/draft/edit a README", "write a changelog", "commit message", "PR description", "release notes", "make this read better", "cut the fluff", "does this sound like AI", "clean up this writing".
---

# Writing

This skill supplies two things a writer doesn't hold in their head: the **format standards** for common documents, and a **reference for catching AI-slop** on an edit pass.

It does **not** set the voice. The register and tone are the writer's judgment — terse where terse is right, room to breathe where it's earned. What follows are standards and checks to write *against*, never a house style to write *in*. Match the piece to its reader first; then apply these.

## 1. Format standards — apply these

Don't improvise a format that already has a standard. Identify the document type and read its reference before drafting.

| Writing this | Read first |
|---|---|
| README | `references/readme.md` |
| CHANGELOG / version bump | `references/changelog.md` |
| Commit message | `references/commit.md` |
| Pull request description | `references/pull-request.md` |
| Release notes | `references/release-notes.md` |

These are the non-negotiable part: a changelog *is* Keep a Changelog, a version bump *is* semver. The skeletons in each reference are the target shape.

## 2. Anti-slop edit pass — a reference, not a rulebook

After a draft exists, check it against the tells. The full catalog — verbatim tell-strings, failure modes, before/after, sources — is in `references/anti-slop.md`; load it for anything heavier than a quick read.

Two things govern the whole pass:

- **Density, not tokens.** The tell is *co-occurrence* — three markers clustered in a paragraph — not any single word. A lone em-dash is fine; one "crucial" is fine. Never run a blocklist: a word-banned draft is its own kind of slop.
- **Weigh every cut against register.** On a terse document (commit, changelog, PR) cut hard — there's no tone to protect. On a piece that earns warmth (a post-mortem, an announcement, a README that greets a stranger), a sentence may carry *tone* rather than a fact. That is not slop; that is the writing. Keep it.

High-signal checks to run from memory (full tables in the reference):

- **Empty sentences** — cut anything that carries no fact *and* no deliberate tone.
- **Hedges** — "may potentially reduce" → "reduces," unless you genuinely don't know.
- **The "not just X, it's Y" antithesis** — rewrite as a direct claim.
- **Scaffolding** — "In today's fast-paced world," "In conclusion," bolted-on future-outlook paragraphs.
- **Inflated vocabulary** — leverage→use, showcase→show, delve into→examine, robust→reliable — only where the plain word is genuinely better, not as a reflex.

## Workflow

1. Identify the document type. If it's in the router, read that reference and follow its skeleton.
2. Draft — in the voice the piece needs.
3. Edit pass against the slop tells, weighed against register. Load `references/anti-slop.md` for a deep pass.
4. Cut again where the piece is terse; leave what carries tone where warmth is earned.
