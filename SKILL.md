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

The flow runs in this order: opening, intake, four gated stages (discovery, positioning, messaging, content strategy with monetization), the final quality check, and the one-pager. Every step hands over one checkable deliverable; the [flow map](references/flow-map.md) lists each step's deliverable, acceptance, where it lands, and which step uses it next. This repository installs one skill. Use its named stages as entry points within `personal-branding`.

## House rules

These rules are shared by every stage and every file in `references/`. They live here only.

1. **Evidence first.** Start with the relevant materials the user shares or asks you to review. Read, fetch, or search before asking, and record the source. Every claim cites a ledger row. Ask only for missing information that affects the decision.
2. **No free proof.** Proof must be something that cost the person time, money, risk, or reputation. Never invent numbers, quotes, clients, proof, or refusals.
3. **The user decides.** Who they serve, what they refuse, what they name, and how they earn are their choices. Recommend, never decide silently.
4. **One question per round.** Number only questions actually asked, starting at Q1 and continuing across stages and sittings. Every round has a recommended answer. Format: `Q<n>: <one plain question>`, `Recommended: <specific answer and the evidence or reason>`, `Other options: (a) ... (b) ...`. Then stop and wait. If the user picks your recommendation, move on. See [interview](references/interview.md).
5. **Deliverables and gates.** Every step ends with **Deliverable**, **Lands in**, and **Acceptance** (yes/no checks). Every gate lists exactly its steps' deliverables. The gate confirm message (not the deliverables) is up to 8 lines, plus what is still inferred, then "Confirm, or tell me what to change." In guided mode, do not continue without a yes.
6. **Language.** Instructions here are English. Talk and write in the user's language, each language written natively, not translated word for word. Load `locales/<lang>/` for templates and phrasing; fall back to `locales/en/` and translate.
7. **Plain words.** No hype vocabulary, no AI-tell openers, no em dashes in artifacts. Use a period, comma, or colon. See [quality](references/quality.md).
8. **Reference creators.** When suggesting creators to compare against, research online for real creators who match this person's positioning and style. Never reuse example names from any built-in list, including `examples/`.
9. **Scope guard.** This skill decides positioning, messaging, content angles, and ICP. If the user raises execution-layer topics (site structure, design, tooling, publishing ops, scheduling), note each in one line under an "Execution backlog" heading in the progress file and do not develop it further, unless the user explicitly asks to switch to execution.

## Scope and mode

Determine scope and mode independently from the request. Use [getting started](references/getting-started.md) to select the entry point and stopping point.

- **Full workflow:** run Intake, Discovery, Positioning, Messaging, and Content Strategy, then assemble the brief. This is the default for a broad branding request.
- **One stage or deliverable:** reuse saved or supplied decisions, fill only dependencies needed for the requested result, deliver it, and stop. A bio request ends with the bio, and an idea-sorting request ends with the backlog. See the [handoff map](references/flow-map.md#entry-and-stop-points).
- **Guided mode (default):** ask one question at a time when a decision is missing. For a full workflow, confirm each stage before advancing. For a scoped request, confirm only decisions that matter to the requested output.
- **Read-only mode:** use for “just draft it,” public audits, or backtests. Skip all questions and confirmations. Use the evidence supplied or available, mark inferences with their sources, and leave unsupported decisions open. For scoped requests, deliver only the requested result. For a full workflow, complete C.2 and deliver the draft at C.3.

## Flow

Run in order, passing the ledger and decisions forward. Step IDs match the [flow map](references/flow-map.md) and the interview tree.

### Opening
Use [getting started](references/getting-started.md).

**G.1 Opening.** Take name, language, and scope from the request. Ask only when an unresolved field changes the work. With supplied context, start at the first useful decision. Off-limit topics start as none until the user names one, and full run or one part comes from the request (default: full run). Links and materials are collected in intake.
**Deliverable:** run header. **Lands in:** progress file. **Acceptance:**
- [ ] Name, language, and scope are recorded from the request, an actual numbered question, or a labelled inference. Number only questions asked.
- [ ] Mode (Guided or Read-only) recorded, and the progress file created.

### Step 0. Intake
Use [intake](references/intake.md). Intake has no confirmation gate; its Step 0 output (0.1 to 0.4 deliverables) hands straight to Stage 1.

**0.1 Sources.** One request for whatever is missing (CV or LinkedIn, site, every handle, 3 to 10 proud or best works, earlier notes), then fetch it all.
**Deliverable:** source list. **Lands in:** progress file. **Acceptance:**
- [ ] Only one request for materials was made.
- [ ] Every source is dated, or marked missing.

**0.2 Evidence ledger.**
**Deliverable:** ledger rows E1... (claim, source, date, cost, type). **Lands in:** progress file. **Acceptance:**
- [ ] Every row has a source.
- [ ] Every `proof` row names what it cost.

**0.3 Bio drift and patterns.**
**Deliverable:** drift table per platform; repeated words, costly thread, energy signal, decisions already made. **Lands in:** progress file. **Acceptance:**
- [ ] Each contradiction cites two ledger rows.
- [ ] Decisions already made are listed for confirmation, not re-asked.

**0.4 Hand-off.** Report what you read, how people file the person today, and the weakest fields, then end with one numbered question: if decisions were already made, one confirm question, and stop; if not, the 1.1 moments question in the same message. On resume, skip any handoff question with an answer already recorded. In Read-only mode, continue to Stage 1 for a full run or stop after the audit when it is the requested output.
**Deliverable:** hand-off summary and one numbered question. **Lands in:** progress file. **Acceptance:**
- [ ] Weakest fields are ranked.
- [ ] Full: the message ends with one question (confirm, or 1.1), never with nothing to answer. Read-only: continue only within the requested scope.

### Stage 1. Discovery
Use [stage 1 discovery](references/stage-1-discovery.md).

**1.1 Moments and traits.** Concrete moments of initiative, hard choices, or recurring questions; the strengths, interests, values, ways of working, and tensions they suggest.
**Deliverable:** 2 to 4 traits or tensions. **Lands in:** progress file; summarised with the brand core in one-pager section 5. **Acceptance:**
- [ ] Each trait cites moments (E#) from at least two contexts.
- [ ] Each interpretation notes another plausible reading.

**1.2 Brand core.** How the strongest traits work together.
**Deliverable:** one-sentence brand core. **Lands in:** one-pager section 5. **Acceptance:**
- [ ] It uses the 1.1 traits.
- [ ] The user corrected or confirmed it (Full), or it is marked *inferred*.

**1.3 Reader and axis.** A real reader's situation the core helps with, and a subject or a lens that shows the traits.
**Deliverable:** reader, situation, axis type, one example work. **Lands in:** one-pager section 5. **Acceptance:**
- [ ] The axis type (subject or lens) is backed by evidence.
- [ ] The reader is concrete enough to name one real person.

**1.4 Reference creators.** Two or three real creators a reader might turn to for the same problem.
**Deliverable:** creator table (main axis, where they win, how this person differs, what to borrow, source) and a difference line. **Lands in:** one-pager section 8. **Acceptance:**
- [ ] Creators were researched online, not taken from a built-in list.
- [ ] The difference line is written: "Unlike [A], [B], [C], you [difference]."

**Gate 1:** traits (1.1), brand core (1.2), reader and axis (1.3), creator table and difference line (1.4).

### Stage 2. Positioning
Use [stage 2 positioning](references/stage-2-positioning.md).

**2.1 Brand description.** Describe the brand before judging it.
**Deliverable:** category and role, 3 to 5 focus areas, promise and method, 2 to 4 adjectives. **Lands in:** one-pager section 1. **Acceptance:**
- [ ] Each adjective is tied to an observable choice in the work.
- [ ] Single-source readings are marked provisional.

**2.2 Filed-as vs. needed.** Draft the needed sentence from the internal statement: `[Name] is the [what] who [why it matters] for [reader], unlike [substitute], because [why now or proof].` Then cut it to one breath.
**Deliverable:** filed-as, needed, and the gap. **Lands in:** one-pager section 1. **Acceptance:**
- [ ] Filed-as is written from current bios and top posts, not intentions.
- [ ] Needed is sayable by someone else in one breath.

**2.3 Test and proof.** Test the needed sentence: legible, desirable, inevitable, in that order; then the proof gate.
**Deliverable:** verdict for each test (yes, weak, or no, with a reason) and 3 to 5 costly proof points (or the label "provisional"). **Lands in:** one-pager section 1 (verdict) and section 4 (proof). **Acceptance:**
- [ ] The first failing test was fixed first.
- [ ] Every proof point cites a ledger row.
- [ ] A stranger could repeat the needed sentence after one read.

**2.4 Refuse list.** Refusals that hurt, plus the incentive-conflict scan.
**Deliverable:** refusals with costs and revisit rules; income conflicts refused or disclosed. **Lands in:** one-pager section 6. **Acceptance:**
- [ ] The user chose each refusal; any inferred refusal is marked.
- [ ] Every possible income was scanned for conflicts.

**2.5 Owned concept.**
**Deliverable:** one named concept with meaning, test, and source. **Lands in:** one-pager section 7. **Acceptance:**
- [ ] It explains, compresses, or provokes.
- [ ] A fan could use it unexplained.

**2.6 Brand container.**
**Deliverable:** which name leads, on which platforms, and the rule for new projects. **Lands in:** one-pager section 10. **Acceptance:**
- [ ] The choice is recorded per platform.
- [ ] The rule for new projects is one line.

**Gate 2:** brand description (2.1), filed-as vs. needed (2.2), verdict and proof (2.3), refuse list (2.4), owned concept (2.5), brand container (2.6).

### Stage 3. Messaging
Use [stage 3 messaging](references/stage-3-messaging.md). Rewrite any line that could predate the diagnosis.

**3.1 Hierarchy and narrative.**
**Deliverable:** four-level message hierarchy (core message, support, give, call to action) and the key narrative. **Lands in:** one-pager section 2. **Acceptance:**
- [ ] Each level cites an E# or Gate 2; the call to action may be "no channel yet".
- [ ] The narrative uses ledger rows and Gate 1 moments only.

**3.2 Voice and POV.**
**Deliverable:** three voice words, three never-sounds-like, style dials, relationship to the reader, one editing rule per voice word with a before/after, and 3 or 4 POV beliefs. **Lands in:** one-pager section 4. **Acceptance:**
- [ ] Each voice word has an editing rule; one before/after is shown.
- [ ] Each belief names the convention it challenges and an E#.

**3.3 Platform roles.**
**Deliverable:** per kept platform: job, message levels, language, CTA target. **Lands in:** one-pager section 2. **Acceptance:**
- [ ] Every kept platform is listed with its language, or "not yet" with the evidence marked weak.
- [ ] CTAs point to one owned channel or offer unless the user decided otherwise.

**3.4 Core slogans and one-liner.** One block per round.
**Deliverable:** 3 or 4 slogan blocks (identity, what-you-do, what-you-give, optional stance line) and a one-liner per language (the requested pair, or the output language plus English, with Traditional Chinese as the second language for English output). **Lands in:** one-pager section 2. **Acceptance:**
- [ ] Each block carries one specific noun from the diagnosis and traces to E# or Gate 2.
- [ ] The one-liner exists in two languages, each written natively, and is repeatable after one hearing.

**3.5 Bios.** For a single-bio request, use the core message, supported proof if available, and the target platform’s limits. Reuse existing slogans if they fit. Deliver only the requested bio. The checks below apply to the unified bio set.
**Deliverable:** unified bio table, a short bio (50 to 70 words in English, the same length in other languages: about 80 to 120 Chinese characters), temporary status text to remove later, and a consistency verdict. **Lands in:** one-pager section 3. **Acceptance:**
- [ ] Every bio uses the same blocks in the same order and respects current limits.
- [ ] Every platform bio being kept carries the shared promise in language that fits the channel.

**3.6 Positioning over time.**
**Deliverable:** past shifts and a revisit trigger. **Lands in:** one-pager section 13. **Acceptance:**
- [ ] Each past shift is dated.
- [ ] The trigger is a date (default 90 days) or an event.

**3.7 Priority asset.** The channel that matters most now, usually the home base.
**Deliverable:** one complete asset (the bio plus a pinned post, an about page, or a newsletter welcome). **Lands in:** one-pager section 12. **Acceptance:**
- [ ] It uses the 3.4 slogans in 3.1 hierarchy order and ends on the call to action.
- [ ] It shows how each brand adjective shaped a line, with one before/after.

**Gate 3:** hierarchy and narrative (3.1), voice and POV (3.2), platform roles (3.3), core slogans and one-liner (3.4), bios (3.5), positioning over time (3.6), priority asset (3.7).

### Stage 4. Content strategy
Use [content strategy](references/content-strategy.md). In a full guided workflow it starts once Gate 3 is confirmed. In a full Read-only workflow it uses available ideas without asking. For a scoped request follow the [handoff map](references/flow-map.md#entry-and-stop-points).

**4.1 Idea dump.** Invite every idea, however rough. With no ideas, propose 5 to 8 starters labelled *proposed*.
**Deliverable:** raw ideas in the user's words. **Lands in:** idea backlog (`personal-branding/<name>-idea-backlog.md`). **Acceptance:**
- [ ] In a full guided workflow, the dump opened right after Gate 3.
- [ ] Ideas are split one per line, nothing merged or judged yet.

**4.2 Consolidation.**
**Deliverable:** deduped ideas with platform and format, flags, and gaps. **Lands in:** idea backlog; flags and gaps in one-pager section 9. **Acceptance:**
- [ ] Every flag says why and offers a reframe.
- [ ] Gaps list reader worries or platforms with no ideas.

**4.3 Content angles.**
**Deliverable:** 4 to 6 angles grouped into 2 or 3 content lines, each with one reader panic; optional umbrella narrative. **Lands in:** one-pager section 9. **Acceptance:**
- [ ] Each angle traces to the 1.4 difference line.
- [ ] Each angle has one panic in the reader's words and proof or a real view.

**4.4 Idea backlog.** Later dumps append; never restart or delete.
**Deliverable:** backlog table (ID, idea, angle, platform and format, panic, priority, status, added, notes). **Lands in:** idea backlog; top priorities in one-pager section 9. **Acceptance:**
- [ ] Every dumped idea is traceable to an entry or merge note. A full strategy assigns an angle or documents why the idea is parked or dropped. A scoped backlog can leave the angle and platform open or provisional.
- [ ] Dropped ideas are marked dropped, not deleted.

**4.5 Two-layer ICP.**
**Deliverable:** reader ICP, paying ICP, reach audience. **Lands in:** one-pager section 5. **Acceptance:**
- [ ] The paying ICP is labelled a hypothesis.
- [ ] The reach audience is kept separate from both ICPs.
- [ ] The target reader would recognise themselves.

**4.6 Monetization.** Path to payment (resonance, trust, desire, pay) and its desire levers. Compare the monetization types (ad-network ads, paid newsletter or membership, sponsorships, online courses, digital products, coaching, consulting, or services) on fit, hours, and energy. Likes are not demand.
**Deliverable:** path to payment and desire levers, types chosen, one earning hypothesis per content line, and money rungs (offer, cheapest test, pass bar, timebox, energy check: would they still want to do it weekly 6 months from now?). **Lands in:** one-pager section 11. **Acceptance:**
- [ ] The types were compared on fit, hours, and energy.
- [ ] Every rung has all five fields, with the pass bar set before the test.
- [ ] Rungs that fail the energy check are dropped or redesigned.

**4.7 First series and pieces.**
**Deliverable:** a series plan (optional; write "none" if there is no series) and the first 3 to 5 pieces (always). **Lands in:** one-pager section 9. **Acceptance:**
- [ ] Pieces cite high-priority backlog IDs.
- [ ] If a series exists, each episode has its own title.

**Gate 4:** idea dump (4.1), consolidation with flags and gaps (4.2), content angles (4.3), idea backlog (4.4), two-layer ICP (4.5), monetization (4.6), first series and pieces (4.7).

## Closing

For a scoped request, check and return the requested deliverable and its open questions. Use C.1 to C.3 for the full workflow only.

**C.1 Shared-understanding check (full guided workflow only).** Send the whole doc, one line per section, then "Is this you? Anything that feels off?"
**Deliverable:** the summary and the user's answer. **Lands in:** progress file. **Acceptance:**
- [ ] The user answered yes.
- [ ] Requested changes were applied.

**C.2 Final quality check.** Run [quality](references/quality.md) silently.
**Deliverable:** checklist result and open questions (deferred items, failures marked open, the execution backlog). **Lands in:** one-pager Open questions. **Acceptance:**
- [ ] Every check passed or is marked open.
- [ ] In Read-only mode, the questions you would have asked are listed.

**C.3 One-pager.** Write from `locales/<lang>/one-pager.md` with `locales/<lang>/phrasing.md`, or the compact templates below.
**Deliverable:** `personal-branding/<name>-positioning.md` (or where the user wants it). **Lands in:** that file. **Acceptance:**
- [ ] Sections 1 to 13 and Open questions appear in order.
- [ ] Only confirmed decisions appear as decisions; readings are marked *inferred*.

## Compact one-pager templates

Offline versions of `locales/<lang>/one-pager.md`; use the full file when available. Keep the order; confirmed decisions only; mark readings *inferred*.

Each line: **en heading** / **zh-TW heading**, then contents and producing steps.

1. **How you are filed vs. how you need to be repeated** / **別人現在怎麼歸類你 vs. 你需要被怎麼轉述**: brand description (2.1); filed-as, needed, gap (2.2); legible/desirable/inevitable (2.3).
2. **One-liner and core slogans** / **一句話介紹與核心 slogan**: one-liner per language and slogan blocks (3.4); message hierarchy and key narrative (3.1); platform roles (3.3).
3. **Bios and consistency check** / **各平台簡介與一致性檢查**: bio table, short bio, temporary status text, verdict (3.5).
4. **Persona** / **人設**: proof (2.3); voice, style dials, editing rules, POV (3.2).
5. **Target audience** / **目標受眾**: traits (1.1) and brand core (1.2); axis type and example work (1.3); reader ICP, paying ICP, reach audience (4.5).
6. **Refuse list** / **不做清單**: refusals, costs, revisit rules, income conflicts (2.4).
7. **Owned concept** / **你擁有的概念**: meaning, test, source (2.5).
8. **Reference creators** / **參考創作者**: creator table with sources and difference line (1.4).
9. **Content lines and idea backlog** / **內容線與點子清單**: lines and angles, with the panic and the difference each expresses (4.3); top backlog priorities (4.4); flags and gaps (4.2); first series and pieces (4.7).
10. **Brand container** / **品牌掛在誰身上**: whose name leads, where, new projects (2.6).
11. **Monetization and desirability** / **變現與渴望**: path to payment and desire levers, types chosen, hypotheses, money rungs with energy check (4.6).
12. **Priority asset** / **優先渠道文案**: ready copy for one channel, how the brand impression shaped it, and one before/after of the same sentence (3.7).
13. **Positioning over time** / **定位會隨時間改變**: past shifts, revisit trigger (3.6).

**Open questions** / **待決問題**: deferred items, failures marked open, execution backlog (C.2).

Titles: `# [Name or show]: positioning one-pager` with `> Version [n], [date]. Built with the personal-branding skill.`; `# 【名字或節目名】：定位一頁紙` with `> 第【n】版，【日期】。以 personal-branding skill 產出。` Phrasing rules per language are in `locales/<lang>/phrasing.md`.

## Progress file

Create `personal-branding/<name>-progress.md` at G.1 for every new run, including scoped work. Reuse it when resuming the same brand. If the client cannot write a file, return the same progress record in chat for the user to save. Save each completed stage there before advancing: its deliverable text or file path, evidence IDs, status (confirmed, inferred, or open), and the next step. Keep the run header, evidence ledger, question numbers and execution backlog there. A one-pager section listed as “Lands in” is where the final brief will display that output. On resume, load this record and the backlog if relevant. For a scoped request, reuse an existing progress file when available and record changes only for the requested scope.

## Out of scope (v2)

Full competitor map, 90-day launch plan, network map, visual identity, ad strategy. Mention the competitor map as v2 only when the user asks for it; do not build it.
