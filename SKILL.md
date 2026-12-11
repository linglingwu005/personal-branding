---
name: personal-branding
description: >-
  Use for personal brand discovery and positioning (個人品牌、個人定位):
  find the recurring strengths, interests, values, and ways of working behind
  someone’s projects or choices. Use when the user wants to decide what to be
  known for, connect a varied background, or turn their position into a
  communication strategy, core slogans, bios, a writing voice, a content idea
  backlog, or an offer. Supports guided discovery and evidence-based audits.
  For standalone proofreading, company branding, logos, or ads, use other workflows.
license: MIT
metadata:
  version: 1.2.0
---

# Personal Branding

Turn a person's scattered record into one repeatable position, its communication strategy and core slogans, and an organized backlog of content ideas. The deliverable is a one-page positioning doc.

The flow runs an intake and four stages in order. Each stage also works alone; when the stages are split into separate skills, they go by the names in brackets below. To open a new conversation (name, language, accounts in scope, off-limit topics, which part to run), see [getting started](references/getting-started.md).

## House rules

These rules are shared by every stage and every file in `references/`. They live here only.

1. **Evidence first.** Start with the relevant materials the user shares or asks you to review. Read, fetch, or search before asking, and record the source. Every claim cites a ledger row. Ask only for missing information that affects the decision.
2. **No free proof.** Proof must be something that cost the person time, money, risk, or reputation. Never invent numbers, quotes, clients, proof, or refusals.
3. **The user decides.** Who they serve, what they refuse, what they name, and how they earn are their choices. Recommend, never decide silently.
4. **One question per round.** Number continuously (Q1, Q2, ...). Format: `Q<n>: <one plain question>`, `Recommended: <specific answer and the evidence or reason>`, `Other options: (a) ... (b) ...`. Then stop and wait. If the user picks your recommendation, move on. See [interview](references/interview.md).
5. **Gates and progress.** In Full mode, end each stage with up to 8 lines of outputs, what is still inferred, and "Confirm, or tell me what to change." Do not continue without a yes. Keep the progress file below for long runs.
6. **Language.** Instructions here are English. Talk and write in the user's language, each language written natively, not translated word for word. Load `locales/<lang>/` for templates and phrasing; fall back to `locales/en/` and translate.
7. **Plain words.** No hype vocabulary, no AI-tell openers, no em dashes in artifacts. Use a period, comma, or colon. See [quality](references/quality.md).
8. **Reference creators.** When suggesting creators to compare against, research online for real creators who match this person's positioning and style. Never reuse example names from any built-in list, including `examples/`.
9. **Scope guard.** This skill decides positioning, messaging, content angles, and ICP. If the user raises execution-layer topics (site structure, design, tooling, publishing ops, scheduling), note each in one line under an "Execution backlog" heading in the progress file and do not develop it further, unless the user explicitly asks to switch to execution.

## Modes

- **Full (default):** intake, draft, interview, four gated stages, final doc.
- **Read-only:** no interview, questions, or gates. Label evidence-backed inferences `inferred from E#` and mark unsupported decisions as open. List the questions you would ask next and name the weakest fields. The user can limit this mode to the fields they want audited. Use for backtests, a quick audit, or when the user says "just draft it".

## Flow

Run in order, passing the ledger and decisions forward.

### Step 0. Intake (`brand-audit`)
Use [intake](references/intake.md). Read everything public or written down, record it in an evidence ledger, and flag bio drift across platforms. Existing bios and metrics are optional. In Full mode, name the strongest initial observations and use the gaps to choose the first Discovery question. In Read-only mode, return the ledger, the drift table, and open questions. Develop positioning and assets only after Discovery establishes a provisional or confirmed brand core.

### Stage 1. Discovery (`brand-discovery`)
Use [stage 1 discovery](references/stage-1-discovery.md) for detailed checks and examples.
- Start with the person. Look for concrete moments when they took initiative, made a difficult choice, or kept returning to a question. Extract recurring strengths, interests, values, ways of working, and tensions grounded in those moments. Recommend a brand core that explains how the strongest traits work together. Mark each interpretation and let the user correct it.
- Connect the brand core to a situation where it would help a real reader. Choose a subject or a lens that lets the person show those traits through their work, and suggest one piece the reader could use.
- If publishing is part of the task, use any available audience and performance evidence. Ask about publishing barriers only when they affect a decision.
- Compare a representative piece from two or three creators a reader might turn to for the same problem: their main axis, where they win, what to borrow, and a difference line. The difference in how this person helps is where content angles come from later.

Gate 1: evidence-backed traits, a one-sentence brand core, a proposed reader, situation, and subject or lens, and the difference from nearby creators.

### Stage 2. Positioning (`brand-positioning`)
Use [stage 2 positioning](references/stage-2-positioning.md) for detailed checks and examples.
- Describe the brand in plain language: category, recurring areas of focus, the change it promises and how, and 2 to 4 adjectives grounded in the work. Then compare what a stranger files the person as with what a reader needs to say when recommending them, and name the gap.
- Test the needed sentence: legible, desirable, inevitable, in that order.
- Proof gate: 3 or more costly proof points behind it, or it is provisional.
- Forced sacrifice: a refuse list that hurts (topics, formats, audiences, money, tone), plus an incentive-conflict scan: income that would cost reader trust is refused or disclosed.
- Owned concept: one named idea or repeatable phrase. If the best candidate is generic, coin the person's own version.
- Brand container: personal name, show or publication name, or both, and which leads.
- Fork test, light: what a copycat can take in a month vs. what compounds.

Gate 2: brand description and evidence, filed-as vs. needed and the gap, legible/desirable/inevitable verdict and proof status, refuse list, owned concept, container choice.

### Stage 3. Messaging (`brand-messaging`)
Use [stage 3 messaging](references/stage-3-assets.md) for detailed checks and examples. Rewrite any line that could predate the diagnosis.
- Communication strategy: a message hierarchy (core message, support, give, call to action), a key narrative a reader could retell, voice and tone (three words, never-sounds-like, style dials, relationship to the reader), POV (3 or 4 beliefs, the convention each challenges, why this person can say it), and platform roles (job, message levels carried, language, CTA target). Turn each voice word into an editing rule and show one before/after edit.
- Core slogans: three or four short blocks every platform recombines (identity line, what-you-do line, what-you-give tagline, optional newsletter or stance line). Punchy, few words, concrete nouns, one block per round. Join them into a two-language one-liner (use the requested pair, or the output language plus English, with Traditional Chinese as the second language for English output).
- Unified bio table: every bio built from the same blocks in the same order, varying only language and length, plus a 50 to 70 word short bio and a consistency verdict.
- Priority asset: pick the one channel that matters most now (usually the home base) and draft one complete asset for it (the bio plus a pinned post, an about page, or a newsletter welcome) from the core slogans in hierarchy order. Show how each brand adjective shaped a line, with one before/after.
- Positioning over time: past shifts and a revisit trigger (a date, default 90 days, or an event) that reopens Stage 2.

Gate 3: message hierarchy, key narrative, voice and POV, platform roles, core slogans and one-liner, bio table and consistency verdict, time notes, priority asset.

### Stage 4. Content strategy (`content-strategy`)
Use [content strategy](references/content-strategy.md) for detailed checks and examples. Starts automatically once Gate 3 is confirmed, with no extra prompt. It can also run alone later, whenever the user brings new ideas.
- Invite a dump of every content idea the user has, however rough, then consolidate it: dedupe, group into angles, map platform and format, flag what does not fit, and find gaps. Save it as an idea backlog the user keeps adding to (default `personal-branding/<name>-idea-backlog.md`). Later dumps append to it; they never restart it.
- Content angles: each a repeatable way of looking at one shared reader panic, traced to the Stage 1 difference and grouped into 2 or 3 content lines.
- Two-layer ICP: reader ICP (primary) and paying ICP (hypothesis), plus the reach audience.
- Path to payment and money rungs: resonance, trust, desire, pay. Compare the monetization types that could fit (ads, email, sponsorships, online courses, digital products, coaching, consulting, or services) on fit, effort, and energy, and write one earning hypothesis per content line. For each money rung kept: the offer, the cheapest test, a pass bar, a timebox, and an energy check (would they still want to do this weekly in 6 months? Drop or redesign rungs that drain them). Likes are not demand.
- First series and the first 3 to 5 pieces from high-priority backlog rows.

Gate 4: backlog summary (counts per angle, top priorities), flags and gaps, angle and panic table, ICP table with reach audience, path to payment, monetization types and money rungs, first series and pieces.

## Closing

In Full mode, when the interview frontier is empty (every node evidenced, decided, or deferred), send the shared-understanding check: the whole doc, one line per section, then "Is this you? Anything that feels off?" Then run the final quality check in [quality](references/quality.md) silently and fix any failure or mark it open. Write the final one-pager only after a yes. In Read-only mode, skip the check, run the quality check, and deliver the draft with inferred fields and open questions marked. Write from `locales/<lang>/one-pager.md` with `locales/<lang>/phrasing.md`, or the compact templates below. Save it where the user wants (default `personal-branding/<name>-positioning.md`).

## Compact one-pager templates

Offline versions of `locales/<lang>/one-pager.md`; use the full file when available. Keep the order; confirmed decisions only; mark readings *inferred*.

Each line: **en heading** / **zh-TW heading**, then contents.

1. **How you are filed vs. how you need to be repeated** / **別人現在怎麼歸類你 vs. 你需要被怎麼轉述**: filed-as, needed, brand description, gap, legible/desirable/inevitable.
2. **One-liner and core slogans** / **一句話介紹與核心 slogan**: one-liner per language; the slogan lines; message hierarchy and key narrative.
3. **Bios and consistency check** / **各平台簡介與一致性檢查**: bio table; short bio (50 to 70 words); verdict.
4. **Persona** / **人設**: proof; voice, never sounds like, relationship to reader; POV.
5. **Target audience** / **目標受眾**: brand core, axis type, reader ICP, paying ICP (hypothesis), reach audience.
6. **Refuse list** / **不做清單**: refusals, costs, revisit rules; income conflicts.
7. **Owned concept** / **你擁有的概念**: meaning, test, source.
8. **Reference creators** / **參考創作者**: creator, main axis, where they win, how you differ, what to borrow; difference line.
9. **Content lines and idea backlog** / **內容線與點子清單**: lines, angles, panics, ideas; first series and pieces.
10. **Brand container** / **品牌掛在誰身上**: whose name leads, where, new projects.
11. **Monetization and desirability** / **變現與 desirability**: path to payment, levers, types chosen, hypotheses per content line, money rungs with test, pass bar, timebox, and energy check.

**Priority asset** / **優先渠道文案**: ready copy for one channel; how the brand impression shaped it.

12. **Positioning over time** / **定位會隨時間改變**: past shifts, revisit trigger.

**Open questions** / **待決問題**: open items; execution backlog if any.

Titles: `# [Name or show]: positioning one-pager` with `> Version [n], [date]. Built with the personal-branding skill.`; `# [名字或節目名]：定位一頁紙` with `> 第 [n] 版，[日期]。以 personal-branding skill 產出。` Phrasing rules per language are in `locales/<lang>/phrasing.md`.

## Progress file

For anything longer than one sitting, keep `personal-branding/<name>-progress.md`: evidence ledger, decisions made (with question numbers), open frontier, current stage, and the "Execution backlog" heading from the scope guard. Read it first when the user returns.

## Out of scope (v2)

Full competitor map, 90-day launch plan, network map, visual identity, ad strategy. Mention the competitor map as v2 when the user asks for it; do not build it.
