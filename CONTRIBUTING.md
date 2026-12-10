# Contributing

Documentation fixes, translations, and examples of real requests that trigger at the wrong time are welcome. Open an issue before changing how the skill chooses an audience, runs the interview, or structures the brief so we can discuss the behavior first.

## Report a problem

Include your agent client and version, the skill version from `SKILL.md`, a short prompt, what happened, and what you expected. Say whether the skill was invoked by name or chosen automatically. Use invented names and redact private bios, contact details, account data, and unpublished work before posting.

## Send a pull request

1. Keep the change focused. Explain what a user will see or do differently.
2. For a description change, try prompts that should trigger and similar prompts that should pass it by. Record the client, model, prompts, and observed results. Use [Agent Skills' description testing guide](https://agentskills.io/skill-creation/optimizing-descriptions) for the test method.
3. For a workflow change, try the affected step with a short mock profile. If the change affects the interview or confirmation steps, check both the default interview and “just draft it.”
4. For a template or translation change, compare the fields against [the English template](locales/en/one-pager.md). See [the locale guide](locales/README.md).
5. Include source links and the applicable license and notices for any material you adapt. Submit original material under the repository's [MIT license](LICENSE).

Follow the [code of conduct](CODE_OF_CONDUCT.md) in project discussions.
