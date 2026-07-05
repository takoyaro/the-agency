# README

A README is the repo's front page and the first thing a visitor sees. Short when the project is simple; overflow goes to `docs/`, not the README.

## The five questions it must answer (GitHub, canonical)
1. What the project does
2. Why it's useful
3. How to get started
4. Where to get help
5. Who maintains and contributes

## Rules
- **Above the fold.** Name, one-line description, and enough to orient the reader at the very top, before any scroll.
- **One-line description, <120 chars**, matching the repo and package-manager descriptions. No blockquote, no title inside it.
- **Placement/precedence (GitHub).** First README found wins, checked `.github/` → repo root → `docs/`. Name it `README.md`.
- **Smallest viable usage example inline** — minimum working example with expected output; link out to longer examples.
- **Relative links, not absolute**, so they resolve on any branch and in clones.
- **Table of contents** only once the file exceeds ~100 lines (GitHub auto-generates an outline from headings for short files).
- **Badges** optional, newline-delimited, no section title.
- **License required and last**; use an SPDX identifier and name the owner.
- No broken links; lint code examples to the project's own standards.

## Section order (Standard Readme; R = required, O = optional)
Title (R) → Banner (O) → Badges (O) → Short Description (R) → Long Description (O) → Table of Contents (R if >100 lines) → Security (O; near top if critical) → Background (O) → Install (R*) → Usage (R*) → Extra Sections (O) → API (O) → Maintainers (O) → Thanks (O) → Contributing (R) → License (R, last).
*Install/Usage optional only for pure-documentation repos.

## Skeleton
```markdown
# Project Name

One-line description of what it does (<120 chars).

[badges, if any]

## Background        <!-- optional: why it exists -->

## Install
​```sh
<install command>
​```

## Usage
​```sh
<smallest working example>
​```
<expected output>

## API               <!-- optional; link to API.md if long -->

## Contributing
Issues and PRs welcome. See [CONTRIBUTING](CONTRIBUTING.md).

## License
[SPDX-ID] © [owner]
```

## Sources
- GitHub, "About READMEs" — https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes
- Standard Readme spec — https://github.com/RichardLitt/standard-readme/blob/main/spec.md
- Make a README — https://www.makeareadme.com/
