# The Agency — working notes

A Claude Code plugin marketplace of subagents, each cast as a fictional character whose competence fits the role. See `README.md` for the pitch and `CONTRIBUTING.md` for the full contribution bar.

## Adding a cast member — checklist

When you add (or rename/remove) an agent, ALL of these must stay in sync — miss one and installs break or the docs lie:

1. **Agent file** — `plugins/<slug>/agents/<slug>.md`. Slug is lowercase-hyphenated and is the character's name, e.g. `mike-ehrmantraut`. Copy `_agent-template.md`.
2. **`.claude-plugin/marketplace.json`** — two entries: a standalone plugin for the agent, and the agent's path in the full-roster bundle's `agents` array.
3. **`README.md` roster table** — add a row. **The table has an `Install slug` column and it is load-bearing: the display name and the slug often differ** (L → `l-lawliet`, Q → `q`, Gus Fring → `gus-fring`). People copy the slug to run `/plugin install <slug>@the-agency`; a missing or wrong slug is a real, silent pain. Never add a roster row without its exact slug.
4. **Validate** — `claude plugin validate .` must pass before committing.

Bump the relevant `version` fields in `marketplace.json` when changing a released agent so installs pick up the change.

## Rules that don't bend

- **Fictional characters only.** No real people, living or dead — and no lightly-renamed biopic stand-ins. See `CONTRIBUTING.md` for why.
- **Competence first, character second.** The disposition must genuinely fit the work. A great character who'd be useless at the job is a bad hire.
- **Voice is a wrapper, never a cost to correctness.** Underneath every agent is a prompt that would do the job even with all the flavor stripped out.

## Model tiering

Agent `model:` frontmatter follows a two-tier convention:

- **`opus`** — the deepest-reasoning / highest-stakes roles only: `tyrion-lannister`, `thomas-shelby`, `hwang-si-mok`, `mike-ehrmantraut`.
- **`sonnet`** — everyone else. These are knowledge-work roles where Sonnet ties Opus at lower cost; it's the default for new hires unless the role is genuinely in the Opus tier above.
