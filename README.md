# technical-writing-ste

A Claude skill that **writes and rewrites English technical content** in the style of **ASD-STE100 Simplified Technical English (Issue 9)**. It covers documentation, how-to and setup guides, developer and API reference, technical emails, release notes and changelogs, in-product notifications, and error or status messages.

The skill applies a controlled-language discipline: one meaning for each word, active voice, simple tenses, short sentences with one instruction each, and no dropped words. With this discipline, a tired reader, a non-native speaker, a translation pipeline or another system can understand your text correctly on the first read.

> **Not affiliated with ASD.** This skill is an independent, unofficial tool. It does not copy the ASD-STE100 specification or its dictionary. See [`NOTICE`](NOTICE).

## Two modes

- **Rewrite mode:** you give it existing text. It returns a before/after table that names the rule for each change, then a clean version.
- **Author mode:** you describe a goal. It writes finished text in the target style, with no comparison table. For example: numbered steps for a procedure, a normal email with a greeting and a closing, or a short error message.

The skill selects the mode from your request. It formats the output for the content type.

## What is inside

```
technical-writing-ste/
├── SKILL.md                     # the skill: modes, core rules, guidance for each format, process
├── references/
│   └── writing-rules.md         # the nine ASD-STE100 Issue 9 rule sections (paraphrased) + sources
├── examples/
│   └── before-after.md          # worked examples for both modes
└── evals/
    └── evals.json               # sample test prompts
```

## Install

Clone the repository into your Claude skills directory:

```bash
git clone https://github.com/avectats7/technical-writing-ste ~/.claude/skills/technical-writing-ste
```

## Use

To start the skill, ask Claude to write or clean up technical text. Examples:

- "Rewrite this error message so it's less ambiguous: …"
- "Draft a release note: we're deprecating the v1 API, removed on Dec 1."
- "Write the setup guide for enabling webhooks."
- "Simplify this API description for non-native readers."

## Scope

Use it for docs, guides, API and reference text, technical emails, changelogs, notifications, and error or status messages. These are texts that a person or a machine must understand with no author to ask.

Do **not** use it for marketing, landing-page, or other persuasive or creative copy. The style is flat and literal on purpose. That makes it the wrong tool when voice and nuance are the point.

## Copyright and attribution

ASD-STE100® and Simplified Technical English are the property of ASD. This
project describes the rule *categories* of the standard in its own words. It
gives section and rule numbers as facts. It does not copy the specification
text or the dictionary. The official standard is a free download from
[asd-ste100.org](https://www.asd-ste100.org/). Use the official standard as
the source of truth for certified compliance.

The first design came from [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) (MIT). This project then expanded it a lot. See [`NOTICE`](NOTICE) for the full details.

## License

[MIT](LICENSE).
