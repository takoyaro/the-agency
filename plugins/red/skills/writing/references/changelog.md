# CHANGELOG (+ Semantic Versioning)

"A curated, chronologically ordered list of notable changes for each version." Based on Keep a Changelog 1.1.0.

## Guiding principles
- Changelogs are **for humans, not machines.**
- An entry for **every single version.**
- **Group the same types of changes.**
- Versions and sections are **linkable.**
- **Latest version first.**
- **Release date shown** for each version.
- **State whether you follow Semantic Versioning.**

## The six categories (exact names)
- **Added** — new features.
- **Changed** — changes to existing functionality.
- **Deprecated** — soon-to-be-removed features.
- **Removed** — now-removed features.
- **Fixed** — bug fixes.
- **Security** — vulnerabilities.

Omit any category with no entries; never leave an empty heading.

## Formatting
- Keep an **`Unreleased`** section at the top; cut a release by renaming it.
- Header: `## [X.Y.Z] - YYYY-MM-DD`, dates in **ISO 8601**.
- Reverse chronological (latest first).
- Anchor + comparison links at the bottom.
- Yanked release: `## [X.Y.Z] - YYYY-MM-DD [YANKED]`.

## The "don't" list
- **Commit-log diffs are not changelogs** — full of noise, merge commits, non-user-facing churn.
- **Don't ignore deprecations** — list them so users can upgrade safely.
- **No regional/ambiguous dates** — ISO 8601 only.
- **Don't be inconsistent** — a changelog that mentions only some changes is as dangerous as none.

## Semantic Versioning — MAJOR.MINOR.PATCH
- **MAJOR** — incompatible API changes.
- **MINOR** — backward-compatible new functionality.
- **PATCH** — backward-compatible bug fixes.
- **0.y.z** — initial development; anything may change, public API not stable.
- Pre-release: `1.0.0-alpha.1` (lower precedence). Build metadata: `1.0.0+2013…` (ignored for precedence).
- A semver project must declare a precise public API.

## Skeleton
```markdown
# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.0] - 2026-07-05
### Added
- ...
### Fixed
- ...

## [1.0.0] - 2026-06-01
### Added
- Initial release.

[Unreleased]: https://.../compare/v1.1.0...HEAD
[1.1.0]: https://.../compare/v1.0.0...v1.1.0
[1.0.0]: https://.../releases/tag/v1.0.0
```

## Sources
- Keep a Changelog 1.1.0 — https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0 — https://semver.org/
