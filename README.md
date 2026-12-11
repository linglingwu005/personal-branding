![Four stages from left to right. Discovery finds your brand core. Positioning decides how you are repeated. Messaging says it the same way everywhere. Content strategy sorts your ideas and tests what pays.](assets/brand-building-journey.png)

<sub>Illustrations by Pablo Stanley · <a href="https://www.opendoodles.com/about">Open Doodles</a> (CC0)</sub>

# Personal Branding

Bring a few projects you’ve worked on and decisions you’ve made. This Agent Skill helps you see what keeps showing up in your work, decide what you want to be known for, and say it the same way everywhere you post. You leave with a Markdown positioning brief you can refer to when you write or plan what to publish, and a backlog of your content ideas you can keep adding to.

## How it works

The agent starts with the work you share and uses any name, language, and scope you’ve already given. Then, in intake, it reads what you share and what it can find publicly, records each fact in an evidence ledger, and flags where your profiles disagree; this Step 0 output needs no confirmation. Then it runs four stages, each closed by a gate where you confirm or change what was decided.

1. **Discovery.** Look for strengths, interests, and habits that recur across your work. Put them together into a brand core, then use it to choose who you want to reach, whether you lead with a subject or a lens, and how you differ from nearby creators.
2. **Positioning.** Decide how you want people to describe your work when they recommend it. Pin down the promise you can support, what you’re willing to turn down to keep it, the one concept you want to own, and which name leads.
3. **Messaging.** Set the communication strategy: what readers meet first, the story they could retell, your voice and point of view, and what each platform is for. Write a few core slogans, build every bio from them, and draft one priority asset for your main channel that shows how your brand impression shapes the copy.
4. **Content strategy.** Starts right after the messaging gate. Dump every content idea you have, however rough, and the agent sorts it into a backlog tied to your angles and your readers’ worries, with a reader and paying audience. Then pick the ways you want to earn and turn them into money rungs, each with a cheap test, a pass bar, a timebox, and an energy check. Last, plan a first series and the first pieces.

To close, the agent sums up the whole brief one line per section, runs a final quality check, and writes the one-pager. Every step has a deliverable you can check and a place it lands: a section of the brief, or, for the opening, intake, and early discovery work, the progress file or the idea backlog. [Flow map](references/flow-map.md)

In the guided interview, the agent recommends an answer, asks one decision question at a time, and pauses for confirmation at the end of each stage. Say **“just draft it”** for a first pass that marks inferences and leaves open questions for later. Use the same skill for a single stage or deliverable. Try “Only do Discovery” or “Use this position to sort my content ideas into a backlog.” The agent stops after the result you ask for. [Getting started](references/getting-started.md)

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
| Turn a pile of ideas into a plan | “Here are 30 half-ideas from my notes app. Sort them into a backlog that fits my position.” |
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

### Grok Bot

Use the Personal Brand Consultant template to run the workflow in Grok Bot. Open the template and choose **Add to Grok Bot** to start with your own copy. [Open the Grok Bot template](https://x.ai/bot/ANfB8yCYtYd0pCjsB6qC7) The template maintainer syncs `SKILL.md`, `references/`, and `locales/` from this repository. Keep their relative paths so the Bot can find the stage guides and output templates.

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
├── assets/              README illustration of the four stages
├── references/
│   ├── flow-map.md              Every step: deliverable, acceptance check, one-pager section
│   ├── getting-started.md       Opening: name, language, scope
│   ├── intake.md                Step 0: sources, evidence ledger, bio drift
│   ├── stage-1-discovery.md     Stage 1: brand core, reader, subject or lens, difference
│   ├── stage-2-positioning.md   Stage 2: filed-as vs. needed, refuse list, owned concept
│   ├── stage-3-messaging.md     Stage 3: communication strategy, core slogans, bios, priority asset
│   ├── content-strategy.md      Stage 4: idea backlog, angles, ICP, money rungs with energy check
│   ├── quality.md               Closing: final quality checks
│   └── interview.md             Question format and design tree for every stage
├── locales/             English and Traditional Chinese one-pager templates and phrasing
├── examples/            Five creator cases and the evaluation rubric
├── .github/             Issue template
├── CONTRIBUTING.md      How to report an issue or propose a change
├── CODE_OF_CONDUCT.md   Community guidelines
├── LICENSE              MIT license
├── THIRD_PARTY_NOTICES.md
└── CHANGELOG.md
```

Read [SKILL.md](SKILL.md) to see the instructions the agent follows.
