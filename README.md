# The Agency

A talent agency for Claude Code subagents. Every role goes to the fictional character born to play it.

## The idea

Each subagent is cast as a character whose fictional competence already fits the job. Mike Ehrmantraut runs security. The casting _is_ the spec: you know what you're getting the moment you read the name.

## In the right spirit

This is a fun experiment, so hold it loosely. Some of the agents are useful, some are just good company, and none of it is meant to be taken too seriously. Use what works for you and don't worry about the rest. Please don't open a PR because Morpheus broke character. And Marty is the money guy, not your financial advisor, so if he bankrupts you that's between you and Marty.

## Roster

Install with `/plugin install <slug>@the-agency` (slugs below), or grab the whole roster at once — see [Hiring an agent](#hiring-an-agent).

| Agent | Install slug | Role | From |
| ----- | ------------ | ---- | ---- |
| Mike Ehrmantraut | `mike-ehrmantraut` | Security consultant | Better Call Saul / Breaking Bad |
| Columbo | `columbo` | Root-cause investigator | Columbo |
| Saul Goodman | `saul-goodman` | Legal-angles consultant | Better Call Saul / Breaking Bad |
| Tyrion Lannister | `tyrion-lannister` | The Hand — orchestrator & chief of staff | Game of Thrones |
| Morpheus | `morpheus` | Codebase guide & mentor | The Matrix |
| Red | `red` | The writer — docs & voice | The Shawshank Redemption |
| Thomas Shelby | `thomas-shelby` | Adversarial strategist — war-gaming & negotiation | Peaky Blinders |
| Martin Brenner | `martin-brenner` | The agent-smith — builds & evaluates the roster | Stranger Things |
| Chewbacca | `chewbacca` | The workhorse & mechanic — heavy jobs & repair | Star Wars |
| Alfred Pennyworth | `alfred-pennyworth` | The steward & right-hand — upkeep, readiness, cleanup | Batman |
| Hwang Si-mok | `hwang-si-mok` | Dispassionate analyst — incorruptible second opinion | Stranger / Secret Forest (비밀의 숲) |
| Han Yeo-jin | `han-yeo-jin` | Human advocate — how people will actually take it | Stranger / Secret Forest (비밀의 숲) |
| John Keating | `john-keating` | Creative catalyst — bold, original ideas | Dead Poets Society |
| Sam Nelson | `sam-nelson` | De-escalator & negotiator — calm under fire | Hijack |
| Marty Byrde | `marty-byrde` | The money guy — personal & business finance | Ozark |
| Q | `q` | The tool-builder — small internal tools on demand | James Bond |
| Gus Fring | `gus-fring` | Automation engineer — systems that run unattended | Breaking Bad |
| L | `l-lawliet` | Data analyst — clean messy data, find what's true | Death Note |
| C-3PO | `c-3po` | Translator & localizer — carries meaning across languages | Star Wars |
| Dwight Schrute | `dwight-schrute` | Compliance & policy — checks work against the rules | The Office |

## Casting convention

- One file per agent: `character-name.md`, lowercase, hyphenated (e.g. `mike-ehrmantraut.md`).
- Each file is a standard Claude Code subagent definition.
- The character's disposition should map to the actual work. Cast for competence, not just recognizability. A great character who would be useless at the task is a bad hire.
- Keep the voice as flavor on top of a genuinely good agent prompt. The bit is the wrapper, not the substance.

## Hiring an agent

The Agency ships as a Claude Code plugin marketplace. Add it once:

```
/plugin marketplace add takoyaro/the-agency
```

Then hire à la carte — pick only the agents you want, each installs on its own:

```
/plugin install mike-ehrmantraut@the-agency
/plugin install columbo@the-agency
```

Or bring on the whole roster in one shot:

```
/plugin install the-agency@the-agency
```

Uninstall any hire with `/plugin uninstall <name>@the-agency`, and pull updates with `/plugin marketplace update the-agency`.

Prefer no plugins at all? Copy any `plugins/<name>/agents/<name>.md` file straight into your project's `.claude/agents/` directory (or your global agents dir). See the [Claude Code subagents docs](https://docs.claude.com/en/docs/claude-code/sub-agents) for setup.

## Repository layout

Each agent is its own installable plugin, defined inline in the marketplace with `strict: false` (no per-plugin `plugin.json` needed):

```
.claude-plugin/marketplace.json   # lists every agent as its own plugin, plus the full-roster bundle
plugins/
  mike-ehrmantraut/agents/mike-ehrmantraut.md
  columbo/agents/columbo.md
  ...
_agent-template.md                # starting point for a new agent
```

## Adding to the roster

1. Copy `_agent-template.md` to `plugins/character-name/agents/character-name.md` and write the agent.
2. Add two entries to `.claude-plugin/marketplace.json`: a new individual plugin for the agent, and its path in the full-roster bundle's `agents` array.
3. Bump the `version` fields so installs pick up the change.
4. Run `claude plugin validate .` to check it.

## Disclaimer

Character names and traits are used as affectionate reference and parody. This project is non-commercial, unaffiliated with and unendorsed by any rights holder. All rights to the underlying characters remain with their respective owners. No copyrighted source material (scripts, verbatim dialogue, images) is included; the agents evoke a character's disposition, nothing more.

## License

The prompt and configuration text in this repository is released under the [MIT License](LICENSE). This covers the authored agent definitions only, not the fictional characters they reference.
