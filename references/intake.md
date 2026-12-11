# Step 0. Intake (brand audit)

Read what already exists about a person, build an evidence ledger, and flag where their platforms disagree. It needs no interview, so it also runs alone as `brand-audit`. As Step 0 of the full flow, the goal is to arrive at the first interview question already knowing everything that is public or written down, so the user only spends time on what only they can answer.

Shared house rules (one question per round, evidence first, plain words, gates and progress, scope guard) live in [SKILL.md](../SKILL.md).

## Modes

- **Read-only (standalone audit):** no questions, no gates. Work from available evidence. Label each inference `inferred from E#` and mark unsupported decisions as open. Finish with the questions you would ask next and the weakest fields. The user may limit it to the fields they want audited.
- **Full (as Step 0):** same reading, then one request for missing inputs, then hand the first open Discovery decision to `brand-discovery` ([stage 1](stage-1-discovery.md)) as Q1.

## 1. Get the pile

Review anything already supplied first. If a context dump is pasted, extract silently and never re-ask what it answers. Otherwise ask once for what is still missing: CV or LinkedIn URL; site, portfolio, newsletter, or blog URLs; every platform handle (IG, Threads, X, YouTube, TikTok, LinkedIn, Substack, podcast, others); 3 to 10 works they are proud of or that performed best; earlier positioning notes, about pages, or decks; numbers they are happy to share (optional).

Suggested wording: "Before I ask you anything, let me read what already exists. Send me whatever you have: CV or LinkedIn, your site, every handle you post from, 3 to 10 pieces you are proud of or that did best, and any notes from earlier attempts. I will read it all, draft a position, and then only ask about the gaps."

## 2. Collect it yourself

- Fetch every URL. For each platform record: bio verbatim, display name, link in bio, follower count, posting cadence from the last 10 posts.
- Read key works in full, not titles. Note which ones the person calls foundational.
- If a page is inaccessible, mark it missing. In Full mode ask for a pasted excerpt only if the gap matters.
- Date every item. Old bios are evidence of past positions, not the current one.
- If the person has no public brand yet, start from projects, actions, and choices.

## 3. Evidence ledger

One table, the source for every later claim.

| # | Claim or fact | Source (URL or file) | Date | What it cost (time, money, risk, reputation) | Type |
|---|---|---|---|---|---|
| E1 | [fact] | [source] | [date] | [cost or none] | proof |

Types: `proof` (costly, checkable), `bio`, `work`, `metric`, `belief` (stated opinion), `offer`, `refusal` (said they will not do it).

## 4. Patterns to extract

- **Repeated words:** nouns and phrases in three or more places are candidate axis words or an owned phrase.
- **Bio drift:** do the platforms describe the same person? List each contradiction with the two ledger rows, in a table: platform, bio verbatim, core promise, name used, link target, date.
- **The costly thread:** experiences that cost the most (years, money, a public failure). These are proof candidates.
- **Energy signal:** what they made fastest, longest, or most often unasked, and what performed best. Overlap is a strong content-line candidate.
- **Already-made decisions:** prices, refusals, a show name, a cadence. Treat as decided; confirm instead of re-asking.

## 5. Hand-off

Summarise: sources used, the most relevant observable patterns, inconsistencies found, and the missing detail most likely to change your reading. Treat early interpretations as tentative.

- In Full mode, say what the sources suggest, e.g. "I read: [list]. People currently file you as '[filed-as]' and you need them to say '[needed]'. The weakest parts are [1], [2], [3]. Let's start there." Then pass the ledger and Q1 to `brand-discovery`.
- In Read-only mode, return the ledger, drift table, and open questions. Do not draft positioning or assets until a brand core exists.
