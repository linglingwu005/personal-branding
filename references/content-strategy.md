# Stage 4. Content strategy: idea backlog, angles, ICP

Take every content idea the user has thought of, however rough, and consolidate it into an idea backlog tied to the position and the audience's worries, with content angles, the reader and paying ICP, money rungs, and a first series. Input: Gates 1 to 3 and the ledger (or a position the user supplies). Step IDs match the [flow map](flow-map.md). Output: Gate 4, which fills one-pager sections 5, 9 and 11, and a backlog file the user keeps adding to.

**When it runs.** In Full mode, automatically right after Gate 3 in [Stage 3](stage-3-messaging.md) is confirmed; no extra prompt. In Read-only mode there are no questions or confirmations: run this stage directly on the ideas already in the ledger, mark every deliverable *inferred* (`inferred from E#`), and list open questions. It can also run alone later, whenever the user brings new ideas.

## 4.1 Idea dump

Open with: "Now let's gather your content ideas. Dump everything you have thought of making: a raw list, a voice-note style stream, half sentences, titles, links, screenshots of notes, things you already made and want to revisit. Order and polish do not matter; I will sort it."

Split the dump into single ideas in the user's own words; do not judge or merge yet.

If the user has no ideas yet, propose 5 to 8 starter ideas from the ledger, audience worries, and best work, labelled *proposed*.

**Deliverable:** raw ideas in the user's words, tagged with the dump number (or 5 to 8 *proposed* starters). **Lands in:** `personal-branding/<name>-idea-backlog.md`. **Acceptance:**
- [ ] Every item in the dump appears as its own idea, in the user's words.
- [ ] Nothing is merged or judged yet; starter ideas, if any, are labelled *proposed*.

## 4.2 Consolidation

1. **Dedupe:** merge ideas that are the same piece; note near-duplicates as variants or a series.
2. **Note candidate angles:** where an idea clearly belongs with others, note it; 4.3 decides the angles. Propose a new angle only when several ideas share a worry that no angle covers.
3. **Map platform and format:** suggest where and how each idea lives (short post, newsletter essay, video, thread, carousel, podcast, tool), using the platform roles from [Stage 3](stage-3-messaging.md).
4. **Flag:** ideas that do not fit the position or tone boundaries (say why, and offer a reframe); ideas missing proof; sensitive or off-limit topics the user named (park them without asking why).
5. **Find gaps:** angles or audience worries with no ideas, platforms with nothing mapped, and ideas the user clearly has energy for.

**Deliverable:** deduped ideas with platform and format; flags; gaps. **Lands in:** `personal-branding/<name>-idea-backlog.md`; flags and gaps in one-pager section 9. **Acceptance:**
- [ ] No two rows are the same piece; merges are noted.
- [ ] Every idea has a platform or format.
- [ ] Each flag says why and offers a reframe or a park.

## 4.3 Content angles

An angle is a repeatable way this person looks at one audience worry, backed by their record. Use decided angles; otherwise draft 4 to 6 from the audience's recurring worries, group into 2 or 3 content lines, and let the dumped ideas confirm or reshape them. Each angle maps to two things: the Stage 1 difference sentence (how this person helps differently) and one reader panic.

| Content line | Angle | Shared panic (reader's words) | Difference it expresses (Stage 1) | Ideas in backlog | Why this person (E#) |
|---|---|---|---|---|---|

Tests: one panic per angle in the reader's words; it traces to the difference sentence; it hosts many pieces; the person has proof or a real view.

**Umbrella narrative (optional):** one sentence above all angles naming the shared feeling and the move this person makes; offer options with a recommendation. It should not preach.

**Deliverable:** 4 to 6 angles in 2 or 3 content lines, each with one reader panic, and the umbrella narrative if chosen. **Lands in:** one-pager section 9. **Acceptance:**
- [ ] Each angle names one panic in the reader's words.
- [ ] Each angle maps to the Stage 1 difference sentence and an E#.
- [ ] Each angle has at least one idea in the backlog, or is listed as a gap.

## 4.4 Idea backlog

Save to `personal-branding/<name>-idea-backlog.md` unless told otherwise.

| ID | Idea (user's words) | Angle | Platform / format | Reader panic | Priority | Status | Added | Notes |
|---|---|---|---|---|---|---|---|---|
| I1 | | | | | high / med / low | idea | [date], dump 1 | flag or merge note |

Status: idea, shortlisted, drafting, published, parked, dropped. Priority: can only be made now, ties to the core belief or paying ICP, and the user's own plan or energy (their plan wins). Show the backlog grouped by angle, then the flags and gaps in a few lines. The user sets the final priorities.

**Append mode (later dumps).** Load the existing backlog first. Give new ideas the next IDs and the next dump number, merge them with existing ideas instead of restarting, keep earlier statuses and the user's decisions, and report only what changed: new ideas, merges, new or reshaped angles, new flags and gaps. Never delete an idea; mark it dropped.

**Deliverable:** backlog table with IDs, angle, priority, status, and a summary (counts per angle, top priorities). **Lands in:** `personal-branding/<name>-idea-backlog.md`; top priorities in one-pager section 9. **Acceptance:**
- [ ] Every dumped idea has a row with ID, angle, priority, status, and dump number.
- [ ] Final priorities are the user's.
- [ ] On a later dump, earlier rows and statuses are kept and only changes are reported.

## 4.5 Two-layer ICP

| | Reader ICP (primary) | Paying ICP (hypothesis) |
|---|---|---|
| Who | [role, stage, field] | [role that buys] |
| Situation | [what is going on] | [problem blocking them] |
| Worry | "[their panic]" | "[their question]" |
| Wants | [from the content] | [what they want solved] |
| Where they meet you | [platform, then newsletter] | [articles, LinkedIn, talks] |
| Would pay for | not yet; later membership, workshop, or tool | [consulting, partnership, talks] |
| How to validate | replies, forwards, tool requests | do people ask to work together because of a piece |

- **Reach audience:** the group with the sharpest worry who share most but have little spending power now. They spread the work; they are not an ICP.
- The paying ICP stays a hypothesis until someone pays or asks. The user may first learn which content line can earn rather than monetize now.

**Deliverable:** reader ICP, paying ICP (hypothesis), and reach audience. **Lands in:** one-pager section 5. **Acceptance:**
- [ ] The reader ICP worry matches a panic from 4.3.
- [ ] The paying ICP is marked as a hypothesis, with a way to validate it.
- [ ] The reach audience is named separately from both ICPs.
- [ ] The target reader would recognise themselves.

## 4.6 Monetization: path to payment and money rungs

Resonance (hooks voice the panic), then trust (evidence-based long-form), then desire (readers want this way of seeing), then pay (something packaged). Desire is the weak link; levers: a signature ritual, an ongoing story, takeaway tools. Likes are not demand.

### Monetization types

| Type | What it is | Fits (audience stage or size) | Effort and energy |
|---|---|---|---|
| Ads | Ad networks or placement ads, paid by views | Large, steady traffic | Low per piece; pays little until traffic is big |
| Email (newsletter or sequences) | Paid tier or sales emails to your own list | Small but engaged list | Steady writing rhythm; you own the channel |
| Sponsorships | A brand pays to reach your readers | Clear niche, a few thousand engaged | Sales and fit checks; disclose each one to keep trust |
| Online courses | A structured path to one result | Proven demand on one topic | Heavy to build, then launch cycles |
| Digital products | Templates, guides, tools sold as files | Repeated "how do you do X" asks | Build once; light upkeep |
| Coaching, consulting, or services | Your time, applied to their problem | Works early, even with few followers | Fast cash; capped by hours |

### Money rungs

**Hypotheses:** one line per content line on whether and how it could earn. They stay hypotheses until a rung's test passes.

The person picks types from the table; each kept type becomes a rung with one row.

| Rung | Offer | Cheapest test | Pass bar | Timebox | Energy check |
|---|---|---|---|---|---|

**Energy check:** would you still want to do it weekly 6 months from now? Drop or redesign rungs that drain you. Set the pass bar before running the test, and prefer signals that cost the buyer something (pre-orders, deposits, booked calls).

**Deliverable:** path to payment with desire levers, chosen monetization types, one hypothesis per content line, and the money rungs table. **Lands in:** one-pager section 11. **Acceptance:**
- [ ] Each chosen type has one line on why it fits this audience now.
- [ ] Every content line has a hypothesis.
- [ ] Every rung has an offer, cheapest test, pass bar set before the test, timebox, and energy check.

## 4.7 First series and pieces

For a long arc worth telling, plan a series from the backlog and ledger, same beats per episode; title each episode on its own. Then shortlist the first 3 to 5 pieces from high-priority rows. Shape each piece: (1) name the shared panic; (2) dig to the real stuck point, with evidence; (3) leave one open thread, no forced conclusion.

**Deliverable:** series plan (if any) and the first 3 to 5 pieces. **Lands in:** one-pager section 9; their rows move to `shortlisted` in `personal-branding/<name>-idea-backlog.md`. **Acceptance:**
- [ ] Each first piece is a high-priority backlog row, cited by ID.
- [ ] Each series episode has its own title and the same beats.

## Gate 4

The deliverables of 4.1 to 4.7: idea dump; consolidation with flags and gaps; content angles in content lines; idea backlog with top priorities; two-layer ICP with reach audience; monetization (path to payment, chosen monetization types, a hypothesis per content line, money rungs with energy check); first series and pieces.

In Full mode, confirm, then return to [the skill instructions](../SKILL.md) for the closing. In Read-only mode, mark them *inferred* and go straight to the closing.
