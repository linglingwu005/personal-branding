---
name: personal-branding
description: >-
  Use for personal brand discovery and positioning (個人品牌、個人定位):
  find the recurring strengths, interests, values, and ways of working behind
  someone’s projects or choices. Use when the user wants to decide what to be
  known for, connect a varied background, or turn their position into a bio,
  writing voice, or offer. Supports guided discovery and evidence-based audits.
  For standalone proofreading, company branding, logos, or ads, use other workflows.
license: MIT
metadata:
  version: 1.1.0
---

# Personal Branding

Turn a person's scattered record into one position the right audience can repeat, then into the words (messaging) and the voice (tone) that carry it. The deliverable is a one-page positioning doc.

## Operating rules

1. **Evidence first.** Start with the relevant materials the user shares or asks you to review. Where access permits, collect the facts yourself and record the source. Ask only for missing information that affects the decision.
2. **Decisions belong to the user.** Who they serve, what they refuse, what they name, and how they make money are choices. Recommend, never decide silently.
3. **One question per round.** Number it, put it at the frontier of the design tree, give your recommended answer and why, then stop and wait. See `references/interview.md`.
4. **No free proof.** Every claim in the doc points to something that cost the person time, money, risk, or reputation. Never invent numbers, quotes, or clients.
5. **Stage gates.** In Full mode, each stage ends with a short summary and an explicit "confirm or change" checkpoint. Do not start the next stage without it.
6. **Language.** Instructions here are English. Talk and write in the user's language. Load `locales/<lang>/` for templates and phrasing; fall back to `locales/en/` and translate.
7. **Plain words.** No hype vocabulary, no AI-tell openers, no em dashes in artifacts. See `references/quality.md`.

## Modes

- **Full (default):** intake, draft, interview, three gated stages, final doc.
- **Read-only:** no interview. Skip all interview questions and confirmation gates. Label evidence-backed inferences with their sources and mark unsupported decisions as open. Include the questions you would ask next. The user can request this mode only for the fields they want audited. Use for backtests, for a quick audit, or when the user says "just draft it".

## Flow

### Step 0. Intake
Use [intake](references/intake.md) to record relevant work, stories, and sources in an evidence ledger. Existing bios and metrics are optional. In Full mode, identify the strongest initial observations and use gaps to choose the first Discovery question. In Read-only mode, carry gaps into the requested draft or audit. Develop positioning and assets after Discovery establishes a provisional or confirmed brand core.

### Stage 1. Discovery
Use [stage 1 discovery](references/stage-1-discovery.md) for detailed checks and examples.
- Start with the person. Look for concrete moments when they took initiative, made a difficult choice, or kept returning to a question. Extract recurring strengths, interests, values, ways of working, and tensions grounded in those moments. Recommend a brand core that explains how the strongest traits work together. Mark each interpretation and let the user correct it.
- Connect the brand core to a situation where it would help a real reader. Choose a topic or a lens that lets the person show those traits through their work, and suggest one piece the reader could use.
- If publishing is part of the task, use any available audience and performance evidence. Ask about publishing barriers only when they affect a decision.
- Compare a representative piece from two or three creators a reader might turn to for the same problem. Use the difference in how this person helps to choose content pillars.

Gate 1: evidence-backed traits, a one-sentence brand core, a proposed reader and situation, and the difference from nearby creators.

### Stage 2. Positioning
Use [stage 2 positioning](references/stage-2-positioning.md) for detailed checks and examples.
- Describe the brand in plain language: category, recurring areas of focus, the change it promises and how, and 2 to 4 adjectives grounded in the work. Then compare what a stranger sees with what a reader would say when recommending it.
- Test the needed sentence: legible, desirable, inevitable, in that order.
- Proof gate: 3 or more costly proof points behind it, or it is provisional.
- Forced sacrifice: a refuse list that hurts (topics, formats, clients, money), plus an incentive-conflict scan: income that would cost reader trust is refused or disclosed.
- Owned concept: one named idea or repeatable phrase. If the best candidate is generic, coin the person's own version.
- Brand container: personal name, show or publication name, or both, and which leads.
- Fork test, light: what a copycat can take in a month vs. what compounds.

Gate 2: brand description and evidence, filed-as vs. needed, refuse list, owned concept, container choice.

### Stage 3. Assets
Use [stage 3 assets](references/stage-3-assets.md) for detailed checks and examples.
- Messaging: two-language one-liner (use the requested pair, or use the output language plus English, with Traditional Chinese as the second language for English output), bios per platform, consistency check across platforms.
- Persona: proof, tone of voice (three words, never-sounds-like, style dials), POV (3 or 4 beliefs, the convention each challenges, why this person can say it).
- Turn the brand impression into concrete editing rules and show a before/after example. Draft one priority-channel asset in full. Derive content pillars from the reference-creator difference, each with a reader problem, sample pieces, and a next-format hypothesis.
- Monetization: hypotheses, a ladder from free to bundle, own product, and network rungs, and a cheap test with a pass bar for each rung. Flag service rungs as a trade-off; run an energy check on every offer.
- Positioning over time: past shifts and a revisit trigger.

In Full mode, Gate 3 is confirmation of the whole brief. Then write the final one-pager from `locales/<lang>/one-pager.md` and save it where the user wants (default `personal-branding/<name>-positioning.md`).

## Progress file

For anything longer than one sitting, keep `personal-branding/<name>-progress.md`: evidence ledger, decisions made (with the round number), open frontier, current stage. Read it first when the user returns.

## Out of scope (v2)

Full competitor map, 90-day launch plan, network map, visual identity, ad strategy. Mention the competitor map as v2 when the user asks for it; do not build it.
