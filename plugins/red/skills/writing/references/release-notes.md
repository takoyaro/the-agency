# Release notes

Not a changelog. A changelog is the complete technical reference; release notes are the curated highlight reel for users. Write the changelog first, then extract and rewrite the relevant items into release notes.

## Changelog vs. release notes
| | Changelog | Release notes |
|---|---|---|
| Audience | Devs, integrators | End users, stakeholders |
| Purpose | Complete reference of all notable changes | Curated highlights of what matters |
| Tone | Terse, factual, categorized | Friendly, benefit-oriented, "you"-language |
| Coverage | Every notable change | Only what users care about |

## Rules
- **Highlights first.** Lead with a summary. Breaking changes and migration steps go at the very top, never buried.
- **Benefit over implementation.** "Reports load faster," not "Optimized SQL query execution." Translate each feature into user value.
- **Match register to reader.** General audience: plain language, direct address, no internal feature names or unexplained acronyms. Developer audience: *do* include API changes, endpoints, version numbers, deprecation timelines, migration steps, code snippets.
- **Consistent groups every release** — New, Improved, Fixed, Deprecated, Removed — same template each time so users build a reading habit.
- **State scope** — all users, or specific plans/roles.
- **Don't skip releases;** include minor fixes only if they solve a real, user-visible pain point.
- **Use visuals** (screenshots, GIFs) for anything non-trivial.

## Per-entry shape
Headline → type label → 2–4 sentence description → benefit statement → optional call-to-action → optional screenshot/doc link.

## Skeleton
```markdown
# [Product] — Version X.Y (2026-07-05)

## Highlights
A 1–3 sentence summary of the most important changes this release.
> ⚠️ Breaking change: [what] — [migration step].  (only if applicable, at top)

## New
- **[Feature]** — what it does and the benefit to you. [Try it →](link)

## Improved
- **[Area]** — what's better now and why it matters.

## Fixed
- Resolved [user-visible problem].

_Full technical details in the [changelog](CHANGELOG.md)._
```

## Sources
- AnnounceKit, "Release Notes Best Practices" — https://announcekit.app/guides/release-notes-best-practices
- Appcues, "Changelog vs. release notes" — https://www.appcues.com/blog/changelog-vs-release-notes
