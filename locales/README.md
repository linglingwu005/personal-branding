# Locales

Each folder holds the output template and phrasing for one language. SKILL.md and `references/` stay in English for every language.

```
locales/
  en/
    one-pager.md   final deliverable template
    phrasing.md    intake message, question and gate wording, slogan rounds, idea-dump invitation, language-specific style notes
  zh-TW/
    one-pager.md
    phrasing.md
```

## Adding a language

1. Copy `locales/en/` to `locales/<code>/`, using a BCP 47 code (`ja`, `ko`, `zh-CN`, `es`, ...).
2. Translate the headings and the phrasing. Keep the section order and the field keys in HTML comments (`<!-- field: core_slogans -->`) unchanged, so tools and diffs can match sections across languages.
3. Rewrite the example lines natively for that language's creators. Do not translate the English examples word for word.
4. Add language-specific banned words and tone notes to `phrasing.md`.
5. Open a pull request. Nothing else needs to change: the skill picks `locales/<user language>/` and falls back to `en`.
