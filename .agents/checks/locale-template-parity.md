---
files:
  - "locales/**"
  - "references/stage-*.md"
  - "references/quality.md"
  - "SKILL.md"
---

# One-pager templates stay in sync across locales and with the stages

Every locale's `one-pager.md` is the same deliverable in a different language. `locales/README.md` requires each locale to keep the English section order and the `<!-- field: ... -->` keys unchanged, and the skill falls back to `locales/en/` when a language is missing. The stage guides (`references/stage-*.md`), the final checklist in `references/quality.md`, and the gates in `SKILL.md` define what the one-pager must contain.

## Requirement

A pull request breaks this check when, after the change:

1. A `locales/<lang>/one-pager.md` has a different set or order of `<!-- field: ... -->` keys, or a different set or order of `##` sections, than `locales/en/one-pager.md`. Unkeyed sections such as "Priority asset" must also be present and in the same position.
2. A field, table column, or prompt was added, removed, or renamed in one locale's one-pager and not in the others. For example, a new "Next format" column in the `en` pillars table needs a matching column in `zh-TW`, and a new `- **Audience fit:** [...]` line in the `en` target-audience section needs a matching line in the `zh-TW` one.
3. A stage guide, the final checklist, or a gate in `SKILL.md` now asks for a new output, drops one, or changes its shape (for example, a ladder rung now needs a timebox), but the one-pager templates were not updated to collect it. The reverse also counts: a template field with no stage that produces it.
4. A new locale folder lacks `one-pager.md` or `phrasing.md`, or uses a folder name that is not a BCP 47 code.

A prompt is a line inside a section that asks for its own output: a line with a bold label (`- **Gap:** [...]`, `**Brand core:** [...]`), a plain labeled line (`Short bio (50 to 70 words): [text]`, `Difference line: "..."`, `Axis type: [...]`), or a bracketed slot that stands alone (`[One specific person: ...]`). Prompts match across locales by meaning and position, not by wording: `**Gap:**` and `**落差：**` are the same prompt, and so are `**[Language 1]:**` and `**中文：**`.

One line can hold several prompts. Each labeled slot inside a line (`Label: [...]`) is its own prompt, including in numbered items, such as `Challenges: [convention]` and `Can say it because: [proof]` in the POV items. Compare these inline slots one by one, in order, just like whole lines. For example, the `en` persona line `- **Tone of voice:** [three words]. Never sounds like: [three things]. Relationship to reader: [peer / guide / analyst / ...]` has three prompts, and the `zh-TW` line must keep all three (`語氣`, `絕不會聽起來像`, `和讀者的關係`). Deleting `和讀者的關係：[...]` breaks this check even though the `**語氣：**` line is still there.

A pull request satisfies this check when every locale's template has the same keys, sections, columns, and prompts (including inline slots) in the same order, and each one maps to an output a stage produces. Translated wording, native example lines, and language-specific length limits (for example, "50 to 70 words" in `en` and "80 到 120 字" in `zh-TW`) may differ. Do not ask for literal translation.

## Why it matters

The final deliverable comes only from the template. If a locale lacks a field, users in that language never get that section, even though the stages asked them for the material. Mismatched keys also stop tools and diffs from matching sections across languages. Release 1.1.0 had to update `locales/en` and `locales/zh-TW` together to match stage changes, which shows how easily one side gets missed.

## Example

Incorrect: the `en` template gains a column, `zh-TW` does not.

```markdown
<!-- locales/en/one-pager.md -->
| Pillar | Expresses | Format and cadence | Next format | Ladder rung |

<!-- locales/zh-TW/one-pager.md -->
| 支柱 | 表達的是 | 格式與頻率 | 對應變現階梯 |
```

Correct: both templates carry the column in the same position.

```markdown
<!-- locales/en/one-pager.md -->
| Pillar | Expresses | Format and cadence | Next format | Ladder rung |

<!-- locales/zh-TW/one-pager.md -->
| 支柱 | 表達的是 | 格式與頻率 | 下一個格式 | 對應變現階梯 |
```

When reporting, name the locale file, the missing or misplaced key, section, column, or prompt, and the stage or template that requires it.
