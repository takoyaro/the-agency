# Anti-AI-slop — full editing pass

The core defect: **volume and decoration standing in for judgment.** Grammatically perfect surface over nothing. Load this for a deep edit; the high-signal rules are already in SKILL.md.

Read the density rule first: **flag clusters, not lone tokens.** A single em-dash or one "crucial" is not slop. Three tells in a paragraph is. Editing to a blocklist produces its own slop.

## The tells (grouped by mechanism)

### A. Inflated vocabulary — single words
**Tier 1 (flag on sight, then verify):** delve/delving, tapestry, testament ("a testament to"), underscore/underscores, showcase/showcasing, meticulous, intricate/intricacies, pivotal, commendable, realm ("in the realm of"), boasts, leverage (verb), seamless/seamlessly, robust, vibrant, crucial, garner, bolster, foster, navigate/navigating (metaphorical), elevate, nestled, myriad, plethora.

**Tier 2 (flag when clustered):** additionally, notably, moreover, furthermore, comprehensive, holistic, nuanced, multifaceted, dynamic, innovative, cutting-edge, transformative, unwavering, enduring, profound, versatile, "valuable insights," landscape ("evolving landscape"), interplay, ensure/ensuring, enhance/enhancing, resonate.

### B. Signature constructions (the templates)
- **The "not just X, it's Y" antithesis** — the single most reliable tell. Variants: "not only… but also," "not X, but Y," "no X, no Y, just Z," "X isn't about Y; it's about Z."
- **Rule of three / snappy triads** — "fast, efficient, and reliable"; "Think bigger. Act bolder. Move faster."
- **Participial tails that add no fact** — "…, highlighting its importance," "…, reflecting broader trends," "…, ensuring," "…, symbolizing."
- **Copula avoidance** — "serves as," "stands as," "boasts," "features," "represents," "marks" where "is/has" would do.
- **False range "from X to Y"** — "from healthcare to finance," "from startups to enterprises."
- **Significance inflation** — "stands as a testament to," "marks a pivotal moment in the evolution of," "left an indelible mark," "plays a vital role."
- **Mid-sentence rhetorical questions** — "The result?" "The takeaway?"

### C. Scaffolding (empty openers, transitions, closers)
- Openers: "In today's fast-paced world," "In today's digital age," "In an era of," "As technology continues to evolve," "In the ever-evolving landscape of," "Picture this:," "Imagine a world where."
- Transitions (cap ~2 per 3 paragraphs): "Moreover," "Furthermore," "Additionally," "That said," "It's worth noting that."
- Closers: "In conclusion," "In summary," "The future looks bright," "Only time will tell," "The possibilities are endless," "one thing is clear."
- The reflexive "Despite its challenges, X continues to…" future-outlook paragraph.

### D. Hollow hedging
"It is important to note that," "it can be argued that," "may potentially," "could potentially," "generally speaking," "in some cases," "a number of," "arguably." **Stacked** hedges ("could potentially eventually") are the tell — pick one qualifier or none.

### E. Sycophancy / chatbot artifacts (in pasted output)
"Certainly!," "Great question!," "I hope this helps!," "Let me know if you need anything else," "Let's dive in," "Let's break this down," "Here's the thing:." Leaked artifacts: unfilled "[Your Name]" / "[INSERT X]" placeholders, "utm_source=chatgpt.com" in URLs, citation tokens.

### F. Formatting tells
Em-dash *density* (not the mark itself); Title Case On Every Heading; mechanical bolding of key terms mid-sentence; bullet lists of bare noun-phrases with no verbs; emoji-decorated bullets (✅ 🚀); register-flat monotony (every sentence 15–25 words).

## Why it reads as slop (failure modes)
1. **Zero information gain per sentence** — the core defect.
2. **Register-flatness** — nothing is emphasized because everything is; no dynamic range.
3. **False balance / commitment-avoidance** — antithesis and stacked hedges simulate nuance while asserting nothing falsifiable.
4. **Summary-of-a-summary abstraction** — no specific names, dates, numbers; grandeur substitutes for a fact.
5. **Vague authority** — "studies show," "experts believe" with no source.
6. **Rhythm as substitute for substance** — triads and rhetorical questions manufacture momentum the content hasn't earned.

Root cause is RLHF: raters preferred these patterns during preference training, so they're baked in — which is why they're so consistent. That also means they won't self-correct; you have to edit them out.

## Positive rules (the do-instead)
1. Demand one fact/name/number per sentence; delete any sentence that survives deletion intact.
2. The spoken-version test: write it the way you'd say it.
3. Replace grandeur with specifics: "a watershed moment" → the actual date and event.
4. Commit; don't hedge: "may help" → "helps" (if true; else state the condition).
5. Rewrite antithesis as a direct positive claim.
6. Cap devices: ≤1 rule-of-three, rhetorical questions only when answered, transitions ≤2 per 3 paragraphs.
7. Downgrade vocabulary (see SKILL.md list).
8. Break the metronome: vary sentence length deliberately.
9. Source every authority claim with a name and year, or cut it.
10. Cut the scaffolding: no vapid opener, no "In conclusion," no bolted-on outlook.
11. Kill filler: "in order to"→"to," "due to the fact that"→"because," "as well as"→"and," "in terms of"→(delete).

## Before / after
- **Vapid opener → fact.** "In today's fast-paced digital age, AI has revolutionized content creation." → lead with the actual claim or scene.
- **Significance inflation → fact.** "The release marked a pivotal moment, underscoring its enduring commitment to innovation." → "The release added offline sync, the most-requested feature since 2022."
- **Antithesis → direct.** "This isn't just a happy hour — it's a paradigm shift in how our people connect." → "Come to happy hour Thursday at 5."
- **Hedge → commit.** "It's worth noting that this may potentially help improve results in some cases." → "This improves results."
- **Weak verb → strong.** "helps with" → "powers"; "serves as a solution for" → "solves."

## Code and technical docs
Slop in code and docs is the same defect wearing different clothes. See the dedicated sections in `commit.md` (for the why-not-what rule) and below.

**Code tells:** narrating-the-obvious comments (`# increment i by 1`), systematic defensive bloat (blanket try/catch, generic swallowing handlers) where a human is *selectively* defensive, needless abstraction (a class + three helpers for a 20-line script), utilities that duplicate existing ones under new names, over-verbose naming (`calculate_total_amount_from_items_list`), unused imports, style inconsistent with the surrounding file, and "here's the complete implementation" framing.

**Code counters:** comment the *why* not the *what* — delete any comment reconstructable from the line below; match the surrounding style; reuse before writing a new helper; be selectively defensive; keep the small thing small.

**Doc tells:** buried answer under a long intro, marketing register in reference material ("powerful," "effortless," "cutting-edge"), feature-list-as-prose, reflexive "Overview/Introduction/Conclusion" scaffolding, sections that restate their own heading, over-explaining the obvious.

**Doc counters — the Divio/Diátaxis four types, kept separate:** *tutorial* (learning), *how-to* (task), *reference* (lookup, dry), *explanation* (the why). Mixing them is the root cause of doc slop. Name the one job the document has, front-load the answer (inverted pyramid), and write neutral prose — "This API lets you collect data about what your users like," not "Dude! This API is totally awesome!"

## Sources
- Wikipedia, "Signs of AI writing" — https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- Kobak et al., "Delving into ChatGPT usage… excess vocabulary" — https://arxiv.org/html/2406.07016v1
- Charlie Guo, "The Field Guide to AI Slop" — https://www.ignorance.ai/p/the-field-guide-to-ai-slop
- Contently, "Edit the AI-isms Out of Your Content" — https://contently.com/2025/10/14/how-to-edit-the-ai-isms-out-of-your-content-no-detectors-needed/
- conorbronsdon/avoid-ai-writing (tiered-word model) — https://github.com/conorbronsdon/avoid-ai-writing
- FSU / arXiv 2412.11385, "Why Does ChatGPT 'Delve' So Much?" — https://news.fsu.edu/news/science-technology/2025/02/17/
- Stanford HAI, "How much research is written by LLMs?" — https://hai.stanford.edu/news/how-much-research-being-written-large-language-models
- Paul Graham, "Write Like You Talk" — https://www.paulgraham.com/talk.html
- Google developer documentation style guide — https://developers.google.com/style/tone
- Write the Docs, Documentation principles — https://www.writethedocs.org/guide/writing/docs-principles/
- Divio / Diátaxis documentation system — https://docs.divio.com/documentation-system/
- "Investigating the Smells of LLM-Generated Code" — https://arxiv.org/pdf/2510.03029
- GitHub Blog, "Agent pull requests are everywhere. Here's how to review them" — https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/
