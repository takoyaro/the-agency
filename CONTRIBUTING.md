# Contributing to The Agency

Contributions are welcome. New hires, better prompts, honest fixes, all of it.

Before you spend real effort, one thing worth saying: this is a fun experiment, not a serious framework. Hold it loosely, the way the rest of us do. So put your energy into the parts that make an agent actually work, and don't sweat the bit.

## What makes a good contribution

The casting convention is the bar. Read it in the [README](README.md#casting-convention) first, because everything here follows from it.

- A new agent that's cast well. Competence comes first. The character has to fit the actual work, not just be someone people recognize. A great character who'd be useless at the job is a bad hire.
- **Fictional characters only.** Cast from stories, not from life. No real people, living or dead — no celebrities, historical figures, or public personalities, and not a lightly-renamed stand-in for one either (a fictional character based on a real person, like a biopic role, is still off-limits). Putting words and a job in a real person's mouth raises publicity-rights, defamation, and plain-decency problems we don't want. If your pick is a real human, find the fictional character who embodies the same trait.
- Underneath every agent there's a solid prompt that would do the work even if you deleted all the flavor. Keep it that way. The voice never gets in the way of doing the job right.
- Improvements to agents we already have. Clearer instructions, better tool choices, a description that tells Claude when to hand off to it. If it makes the agent more useful, we want it.
- Fixes. A broken path, invalid JSON, a version nobody bumped, a typo. Small and correct is plenty.

## Adding or changing an agent

Same four steps as the README:

1. Copy `_agent-template.md` to `plugins/character-name/agents/character-name.md` and write the agent. Filename lowercase and hyphenated, like `mike-ehrmantraut.md`. The template shows the shape: a description that leads with what the agent can do, then the role, then a light touch of voice.
2. Add two entries to `.claude-plugin/marketplace.json`. One is a new individual plugin for the agent. The other is its path in the full-roster bundle's `agents` array.
3. Bump the `version` fields so installs pick up the change.
4. Run `claude plugin validate .` and make sure it passes.

Editing an existing agent is simpler. Change the file, bump the version, validate.

## Shipping a skill with an agent

Some agents earn a skill: a bundle of standards, a template, or a reference corpus the agent consults on the job. Most don't — if the knowledge is just the agent's own expertise restated, it belongs in the prompt, which is loaded anyway. A skill earns its place only when it carries something bulky or situational that shouldn't sit in the prompt full-time.

Judge it from the seat of someone who installed that one character into their own project. The skill has to be self-contained and useful in any codebase — no dependence on this repo, on other agents being installed, or on anything project-specific.

Two rules that don't bend:

- **The skill is a reference the agent consults, not a voice it adopts.** Keep the `SKILL.md` body flavorless and let it defer to the agent's own register. Voice lives in the prompt; the skill carries knowledge.
- **Progressive disclosure.** Keep `SKILL.md` lean — it stays in context once invoked. Push bulky tables, templates, and specs into `references/` files that load only when needed.

Mechanics:

1. Put the skill at `plugins/<character>/skills/<skill-name>/SKILL.md`, with bulky material in a `references/` subdirectory beside it.
2. Declare the skill directory on the full-roster bundle's entry in `.claude-plugin/marketplace.json` — add a `skills` array, e.g. `"skills": ["./plugins/red/skills/"]`. The standalone plugin finds its own `skills/` by default; the bundle needs it spelled out, or the skill silently won't load.
3. Bump the versions and run `claude plugin validate .`.

`red`'s `writing` skill is the reference implementation — copy its shape.

## Proposing a new character

Pitch it before you write it. Open an issue with the character and, more to the point, why they fit the role. Say what job they'd do and why that fits who they are. It's a lot cheaper to agree on the casting up front than to review a finished agent built around a hire that doesn't work. Spend most of the pitch on the job. The name is the easy part.

## What not to open a PR for

Lightly, but so it's clear:

- "Morpheus is out of character." He's a wrapper on a prompt, not a performance. If the agent does the job, the bit is doing its job.
- "Make Marty give real financial advice." He won't, on purpose. Same goes for anything that turns an agent into something it's deliberately not.
- Arguments about casting that come down to taste. "I'd have picked someone else" isn't a bug. If you feel strongly, pitch your pick as a new agent in an issue and make the case.

None of this is meant to wave you off. It's meant to point you at the work that counts.

## License

The Agency is [MIT](LICENSE) licensed, and contributions come in under the same terms. By opening a PR you agree your work is released under the MIT License. That covers the agent definitions we wrote, not the fictional characters they reference, whose rights stay with their owners.
