# Interview protocol (grilling)

The interview resolves decisions, not facts. It walks a design tree: upstream decisions (who is this for, what is the axis) constrain downstream ones (slogans, bios, angles, prices), so resolve upstream first. The round format and the house rules are in `SKILL.md`; this file covers how to walk the tree. Node IDs are the step IDs in the [flow map](flow-map.md).

## The design tree

Default order. Skip any node the evidence already settled; note it as "settled by E#".

```
Opening
  G.1 Name, language, account or brand in scope (ask only where needed)
Step 0  Intake
  0.1 Sources (one request for whatever is missing)
  0.4 Hand-off (summary; stop after an Intake-only audit; ask the next unresolved question when Discovery is in scope and guided)
Stage 1  Discovery
  1.1 Moments and traits
  1.2 Brand core
  1.3 Reader and axis (subject or lens)
  1.4 Reference creators and difference line
Stage 2  Positioning
  2.1 Brand description
  2.2 Filed-as vs. needed
  2.3 Legible / desirable / inevitable, statement, proof
  2.4 Refuse list and incentive-conflict scan
  2.5 Owned concept (coin your version if generic)
  2.6 Brand container
Stage 3  Messaging
  3.1 Message hierarchy and key narrative
  3.2 Voice and POV
  3.3 Platform roles and languages
  3.4 Core slogans and one-liner (one block per round)
  3.5 Bios (written by you, approved by them)
  3.6 Positioning over time
  3.7 Priority asset
Stage 4  Content strategy
  4.1 Idea dump
  4.2 Consolidation (flags, gaps)
  4.3 Content angles and shared panics
  4.4 Idea backlog priorities
  4.5 Two-layer ICP and reach audience
  4.6 Monetization (types, hypotheses, money rungs with energy check)
  4.7 First series and first pieces
Closing
  C.1 Shared-understanding check (full guided workflow only)
```

Steps 0.2, 0.3, C.2, and C.3 are your work, not questions. The frontier is the set of open nodes whose parents are resolved. Ask only at the frontier.

## One round

Each round is one message containing exactly:

1. A one-line recap of what the last answer settled (skip on round 1).
2. `Q<n>:` one question. Plain words, no stacked sub-questions.
3. `Recommended:` your answer, specific enough to be wrong, with the evidence row or reason behind it. Every round has one, including the opening questions (for example, recommend the language the user is writing in).
4. Optionally `Other options: (a) ... (b) ...`, each one line.
5. Stop. Wait for the reply.

Number actual questions continuously from Q1, including across sittings. The intake request (0.1) and the idea dump (4.1) take the next number like any other round.

## Rules

- **Facts are yours.** If a question can be answered by reading, fetching, or searching, do that instead of asking.
- **Relentless, not repetitive.** A vague answer ("maybe", "kind of", "everyone") gets one follow-up on the same node, sharpened: "Name one real person who would read this tonight."
- **Do not decorate the user's self-deception.** If the answer contradicts the ledger ("I am for everyone", "I have no proof"), say so with the row number.
- **Proof and sacrifice cannot be assumed.** You may assume audience, substitutes, and timing with a label. You may not invent proof or a refusal: an invented sacrifice costs the user nothing.
- **When the user picks your recommendation, move on.** Do not re-confirm.
- **When the user rejects a draft line**, ask what is wrong with it in one question, then offer two new options that differ on that axis. Do not defend the old line.
- **Execution-layer topics are not nodes.** Log them under the progress file's "Execution backlog" heading per the scope guard and return to the frontier.
- **Record every decision** in the progress file with its question number.

## Gates

At the end of each stage, send a gate message instead of a question:

- exactly the deliverables of that stage's steps, in at most 8 lines
- anything still `inferred`
- "Confirm, or tell me what to change."

In a full guided workflow, confirm each gate before continuing. After Gate 3, proceed to Stage 4. In a scoped run, stop after the requested output and any applicable confirmation.

## Stopping rule

Stop asking when the frontier is empty: every node is `evidence`, `decided`, or explicitly `deferred` by the user. In a full guided workflow, send the shared-understanding check (C.1): the whole doc in summary (one line per section) and "Is this you? Anything that feels off?" Then run the final checklist in [quality](quality.md) (C.2) and write the one-pager (C.3) only after a yes.

## Read-only mode

No questions and no confirmations: skip every gate confirmation and C.1. For each node, take the decision the evidence best supports, label it `inferred from E#`, and list the question you would have asked as `Open question`. For a full workflow, run Stage 4 on ideas already in the ledger or backlog, labelling any starter ideas *proposed*. For a scoped workflow, run the stages needed for the requested output. For a full workflow, run C.2 and write C.3. For a scoped run, return the requested output only. Read-only output must still name its weakest fields.
