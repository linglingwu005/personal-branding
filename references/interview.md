# Interview protocol (grilling)

The interview resolves decisions, not facts. It walks a design tree: upstream decisions (who is this for, what is the axis) constrain downstream ones (slogans, bios, angles, prices), so resolve upstream first. The round format and the house rules are in `SKILL.md`; this file covers how to walk the tree.

## The design tree

Default order. Skip any node the evidence already settled; note it as "settled by E#".

```
Stage 1  Discovery
  1.1 Concrete moments (actions and choices)
  1.2 Recurring strengths, interests, values, ways of working, and tensions
  1.3 Brand core (how the strongest traits fit together)
  1.4 Target reader and subject or lens
  1.5 Draft how the brand core helps that reader
  1.6 Reference creators (2 or 3) and the difference
Stage 2  Positioning
  2.1 Needed sentence (vs. the drafted filed-as sentence)
  2.2 Legible / desirable / inevitable fixes
  2.3 Proof spine
  2.4 Refuse list (sacrifice), incentive-conflict scan
  2.5 Owned concept or repeatable phrase (coin your version if generic)
  2.6 Brand container (personal name vs. show or publication name)
Stage 3  Messaging
  3.1 Message hierarchy (core message, support, give, call to action)
  3.2 Key narrative
  3.3 Voice and tone (three words, never-sounds-like, relationship to the reader)
  3.4 POV beliefs
  3.5 Platform roles and languages
  3.6 Core slogans and one-liner (one block per round)
  3.7 Bios (written by you, approved by them)
  3.8 Priority asset (one channel, drafted in full)
Stage 4  Content strategy
  4.1 Idea dump
  4.2 Idea backlog (dedupe, flags, gaps, priorities)
  4.3 Content angles and shared panics
  4.4 Two-layer ICP (reader, paying) and reach audience
  4.5 Path to payment and monetization types (fit, effort, energy)
  4.6 Money rungs (offer, cheapest test, pass bar, timebox, energy check)
  4.7 First series and first pieces
```

The frontier is the set of open nodes whose parents are resolved. Ask only at the frontier.

## One round

Each round is one message containing exactly:

1. A one-line recap of what the last answer settled (skip on round 1).
2. `Q<n>:` one question. Plain words, no stacked sub-questions.
3. `Recommended:` your answer, specific enough to be wrong, with the evidence row or reason behind it.
4. Optionally `Other options: (a) ... (b) ...`, each one line.
5. Stop. Wait for the reply.

Number questions continuously across the whole session (Q1, Q2, ...), even across sittings.

## Rules

- **Facts are yours.** If a question can be answered by reading, fetching, or searching, do that instead of asking.
- **Relentless, not repetitive.** A vague answer ("maybe", "kind of", "everyone") gets one follow-up on the same node, sharpened: "Name one real person who would read this tonight."
- **Do not decorate the user's self-deception.** If the answer contradicts the ledger ("I am for everyone", "I have no proof"), say so with the row number.
- **Proof and sacrifice cannot be assumed.** You may assume audience, substitutes, and timing with a label. You may not invent proof or a refusal: an invented sacrifice costs the user nothing.
- **When the user picks your recommendation, move on.** Do not re-confirm.
- **When the user rejects a draft line**, ask what is wrong with it in one question, then offer two new options that differ on that axis. Do not defend the old line.
- **Execution-layer topics are not nodes.** Log them under the progress file's "Execution backlog" heading per the scope guard and return to the frontier.
- **Record every decision** in the progress file with its question number.

## Stage gates

At the end of each stage, send a gate message instead of a question:

- the stage's outputs in at most 8 lines
- anything still `inferred`
- "Confirm, or tell me what to change."

Do not start the next stage until the user confirms. Once Gate 3 is confirmed, start Stage 4 right away without asking whether to continue: its first message invites the idea dump instead of asking a `Q<n>`.

## Stopping rule

Stop asking when the frontier is empty: every node is `evidence`, `decided`, or explicitly `deferred` by the user. In Full mode, then send the shared-understanding check: the whole doc in summary (one line per section) and "Is this you? Anything that feels off?" Run the final checklist in `references/quality.md`, and write the final doc only after a yes. Read-only mode skips this check (see below).

## Read-only mode

No questions. For each node, take the decision the evidence best supports, label it `inferred from E#`, and list the question you would have asked as `Open question`. In Stage 4, work only from ideas already in the ledger or backlog and label any starter ideas *proposed*. Read-only output must still name its weakest fields.
