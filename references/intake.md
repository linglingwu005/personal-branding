# Step 0. Intake (brand audit)

Read what already exists about a person, build an evidence ledger, and flag where their platforms disagree. It can run on its own within `personal-branding`. As Step 0 of the full flow, the goal is to arrive at the first Discovery question already knowing everything that is public or written down, so the user only spends time on what only they can answer.

Shared house rules live in [SKILL.md](../SKILL.md).

## Modes

- **Read-only:** no questions, no gates. Work from available evidence. Label each inference `inferred from E#` and mark unsupported decisions as open. When only an audit was requested, stop after intake with the questions you would ask next and the weakest fields; the user may limit it to the fields they want audited. As part of a Read-only full run, continue after 0.4 (see 0.4).
- **Full (as Step 0):** same reading, with one request for missing materials. At 0.4, ask a follow-up only when Discovery is in scope (see 0.4).

## 0.1 Sources

Start from what you already have: the run header from G.1 in [getting started](getting-started.md) and anything the user has pasted or attached. If a context dump is pasted, extract it silently. Never re-ask a name, language, scope, or anything a dump already answers.

In guided mode, ask once, as the next numbered question, for what is still missing: CV or LinkedIn URL; site, portfolio, newsletter, or blog URLs; every platform handle (IG, Threads, X, YouTube, TikTok, LinkedIn, Substack, podcast, others); 3 to 10 works they are proud of or that performed best; earlier positioning notes, about pages, or decks; numbers they are happy to share (optional). Offer to read public pages yourself.

Suggested wording, as a numbered round with a recommendation: the intake message in `locales/<lang>/phrasing.md`.

**Deliverable:** source list: every URL, handle, file, and work, fetched or marked missing, with its date.
**Lands in:** `personal-branding/<name>-progress.md`.
**Acceptance:**
- [ ] Materials were requested at most once (Full) or not at all (Read-only).
- [ ] Nothing from the run header or a pasted dump was asked again.
- [ ] Every source has a date, or is marked undated.

## 0.2 Evidence ledger

- Fetch every URL. For each platform record: bio verbatim, display name, link in bio, follower count, posting cadence from the last 10 posts.
- Read key works in full, not titles. Note which ones the person calls foundational.
- If a page is inaccessible, mark it missing. In guided mode ask for a pasted excerpt only if the gap matters; this is the only second ask allowed after 0.1.
- Date every item. Old bios are evidence of past positions, not the current one.
- If the person has no public brand yet, start from projects, actions, and choices. Record platforms and bios as "not yet" and mark that evidence weak; this is not a failure.

One table, the source for every later claim:

| # | Claim or fact | Source (URL or file) | Date | What it cost (time, money, risk, reputation) | Type |
|---|---|---|---|---|---|
| E1 | [fact] | [source] | [date] | [cost or none] | proof |

Types: `proof` (costly, checkable), `bio`, `work`, `metric`, `belief` (stated opinion), `offer`, `refusal` (said they will not do it).

**Deliverable:** evidence ledger (E1, E2, ...).
**Lands in:** `personal-branding/<name>-progress.md`; every E# cited in the one-pager points here.
**Acceptance:**
- [ ] Every platform in the source list has a `bio` row with the bio verbatim, or the ledger says "not yet" (no platform), marked weak.
- [ ] Every row has a source and a date.
- [ ] Inaccessible sources are marked missing, not guessed.
- [ ] `proof` rows name what the fact cost.

## 0.3 Bio drift and patterns

- **Bio drift:** do the platforms describe the same person? Build a table: platform, bio verbatim, core promise, name used, link target, date. List each contradiction with its two ledger rows.
- **Repeated words:** nouns and phrases in three or more places are candidate axis words or an owned phrase.
- **The costly thread:** experiences that cost the most (years, money, a public failure). These are proof candidates.
- **Energy signal:** what they made fastest, longest, or most often unasked, and what performed best. Overlap is a strong content-line candidate.
- **Already-made decisions:** prices, refusals, a show name, a cadence. Treat as decided and confirm instead of re-asking.

**Deliverable:** bio drift table, plus a candidate list (axis words or owned phrase, proof candidates, content-line candidates, already-made decisions), each with E#.
**Lands in:** `personal-branding/<name>-progress.md`. Used by 2.2 (filed-as), 2.5 (repeated words), 3.5 (bios), and 4.3 (content-line candidates).
**Acceptance:**
- [ ] Every platform appears in the drift table.
- [ ] Each contradiction cites two ledger rows.
- [ ] Each candidate cites at least one E#.

## 0.4 Hand-off

On resume, reuse the recorded summary and skip any handoff question that already has a recorded answer.

Summarise in a few lines: sources used, the strongest patterns, inconsistencies found, the weakest fields, and the missing detail most likely to change your reading. Treat early interpretations as tentative.

- For an Intake-only audit in either mode, deliver the summary, evidence ledger, drift table where applicable, and open questions. Stop at 0.4.
- When Discovery is in scope and the run is guided, say what the sources suggest, e.g. "I read: [list]. People currently file you as '[filed-as]'. The weakest parts are [1], [2], [3]." Then end the message with exactly one numbered question, so the turn never ends with nothing to answer:
  - If decisions were already made (prices, refusals, a show name), ask one confirm question that lists them, with "keep them as decided" as the recommendation, and stop.
  - If there are none, do not stop: ask the [1.1](stage-1-discovery.md) moments question in the same message.
- In Read-only mode, return the ledger, the drift table, and the open questions. As a standalone audit, stop here. In a Read-only full run, continue through Stage 1 to C.3 without asking; draft positioning only after the 1.2 brand core exists.

**Deliverable:** hand-off summary (strongest observations, filed-as today, weakest fields ranked) and open questions. When Discovery is in scope and a guided decision is missing, ask the applicable confirmation or 1.1 moments question.
**Lands in:** `personal-branding/<name>-progress.md` (open frontier).
**Acceptance:**
- [ ] The weakest fields are ranked.
- [ ] Intake-only audits stop at 0.4. Guided runs proceed with a question only if Discovery is in scope and a decision is still open. Read-only runs list open questions without asking them.
- [ ] Decisions already made are confirmed, not re-asked.

## Step 0 output

No confirmation gate; intake hands straight to Discovery.

- 0.1 Source list
- 0.2 Evidence ledger
- 0.3 Bio drift table and candidate list
- 0.4 Hand-off summary
