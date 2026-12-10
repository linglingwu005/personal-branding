![Four steps from left to right. Intake collects your stories. Discovery finds your brand core. Positioning defines the narratives. Assets builds your brand strategy.](assets/brand-building-journey.png)

<sub>Illustrations by Pablo Stanley · <a href="https://www.opendoodles.com/about">Open Doodles</a> (CC0)</sub>

# Personal Branding

Bring a few projects you’ve worked on and decisions you’ve made. This Agent Skill helps you see what keeps showing up in your work, decide what you want to be known for, and write a first piece for a channel you want to use. You leave with a Markdown positioning brief you can refer to when you write or plan what to publish.

## How it works

1. **Intake.** The agent records what you share, checks what it can verify, and finds the gaps worth asking about.
2. **Discovery.** Look for strengths, interests, and habits that recur across your work. Put them together into a brand core, then use it to choose who you want to reach.
3. **Positioning.** Decide how you want people to describe your work when they recommend it. Pin down the promise you can support and what you’re willing to turn down to keep it.
4. **Assets.** Choose a format and channel you can sustain. Draft your one-liner, bios, and voice notes, then write one complete piece for that channel. If you explore a paid offer, the brief gives you a small test and a threshold for moving ahead.

In the guided interview, the agent recommends an answer, asks one decision question at a time, and pauses for confirmation at the end of each stage. Say **“just draft it”** for a first pass that marks inferences and leaves open questions for later.

The brief follows your language and includes a one-liner in two languages. Specify a pair if you have one in mind. [English template](locales/en/one-pager.md) · [Traditional Chinese template](locales/zh-TW/one-pager.md)

## Why I built this

I found good skills for individual decisions. Matt Pocock’s interview skills helped me ask one question at a time. Positioning with Ekram helped me test what I wanted people to remember. The skills from Brand-building-skills and Wondelai helped turn those decisions into copy. I wanted to carry that thinking through to the format and channel, because how you publish affects what people get to see of your work. [Upstream credits](THIRD_PARTY_NOTICES.md)

I start with what you keep doing and what you care enough about to keep investigating. Say you notice what goes unsaid at work and ask the follow-up questions other people skip. That could give a show its premise. You could carry the same point of view into a newsletter later.

I’m sharing the skill so other creators can try it and improve it with examples from their own work. If you use Grok, Claude Code, ChatGPT, Codex, or another assistant, share the prompt and the moment when it helped you make a decision or got you stuck. [How to contribute](CONTRIBUTING.md)

## When to use it

| If you want to… | Try asking… |
| --- | --- |
| Find a brand core before you start publishing | “Here are three projects and the parts I took the lead on. What connects them?” |
| Make sense of a varied background | “I’ve worked in design, product, and education. Read my portfolio and help me decide what to be known for.” |
| Carry one position across several profiles | “What should my LinkedIn bio and newsletter About page both say about me?” |
| Define a voice an editor can use | “Read these essays and show me how you’d edit a paragraph to sound like me.” |
| Decide if an offer fits your brand | “Readers keep asking me about hiring. Does a paid workshop fit what they come to me for?” |
| Get a first pass without an interview | “Use my site and these three posts to audit my positioning. Just draft it and mark what you had to infer.” |

你也可以直接用繁體中文問「我同時寫產品、職涯和創作者經濟。請看這三篇代表作，幫我找出讀者會記得的個人品牌主軸。」

## Install and try it

Download or clone the repository. Run the commands from the directory containing the `personal-branding` folder. If you downloaded a ZIP, rename the extracted folder to `personal-branding`.

**Codex CLI**

```bash
mkdir -p "$HOME/.agents/skills"
cp -R personal-branding "$HOME/.agents/skills/"
```

Start a new session and mention `$personal-branding` in your prompt. For a project-only install, put the folder under `.agents/skills/` in the project. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

**Claude Code**

```bash
mkdir -p "$HOME/.claude/skills"
cp -R personal-branding "$HOME/.claude/skills/"
```

Start a new session and type `/personal-branding` followed by your request. For a project-only install, put the folder under `.claude/skills/` in the project. [Claude Code skill documentation](https://code.claude.com/docs/en/skills#choose-where-skills-load)

Both clients can select the skill when the request matches its description. To try it, share a résumé, work sample, or a few stories about what you did and why. A link or pasted excerpt works.

## Case studies and evaluation

To test the skill on an established brand, give it the creator’s public work before showing it the case file. Use the rubric to check whether the analysis finds the traits behind the work, explains how they shape the position, and carries them into the copy. [Creator case studies](examples/README.md) · [Evaluation rubric](examples/method.md#established-brand-rubric)

Three cases also contain historical exercises. The runner knew how the brands developed, and one exercise uses an archive capture after its stated cutoff. Those details matter when you read the scores. [Historical exercises and caveats](examples/README.md#historical-exercises)

## Contribute

Open an issue with the client, skill version, and a prompt that reproduces the problem. If you have a better question, a new case, or a translation, send a pull request. [Contribution guide](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md)

## License and credits

The project’s original material is under MIT. The notices list the sources and terms for adapted material and artwork. [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## What’s in the repo

```text
personal-branding/
├── README.md            This guide
├── SKILL.md             Skill entry point, modes, and workflow
├── assets/              README illustration
├── references/          Intake, interview, stage guides, and quality checks
├── locales/             English and Traditional Chinese templates and phrasing
├── examples/            Five creator cases and the evaluation rubric
├── .github/             Issue template
├── CONTRIBUTING.md      How to report an issue or propose a change
├── CODE_OF_CONDUCT.md   Community guidelines
├── LICENSE              MIT license
├── THIRD_PARTY_NOTICES.md
└── CHANGELOG.md
```

Read [SKILL.md](SKILL.md) to see the instructions the agent follows.
