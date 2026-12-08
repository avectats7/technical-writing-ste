# technical-writing-ste

A Claude skill that **writes and rewrites English technical content** in the style of **ASD-STE100 Simplified Technical English (Issue 9)**. It covers documentation, how-to and setup guides, developer and API reference, technical emails, release notes and changelogs, in-product notifications, and error or status messages.

The skill applies a controlled-language discipline: one meaning for each word, active voice, simple tenses, short sentences with one instruction each, and no dropped words. With this discipline, a tired reader, a non-native speaker, a translation pipeline or another system can understand your text correctly on the first read.

> **Not affiliated with ASD.** This skill is an independent, unofficial tool. It does not copy the ASD-STE100 specification or its dictionary. See [`NOTICE`](NOTICE).

## What makes it different

"Write this in plain English" makes text shorter, and a shorter sentence can still have two readings. A rewrite that looks simpler can quietly drop the condition that mattered. This skill uses a real standard, ASD-STE100 Issue 9, and puts precision ahead of brevity: if a shorter sentence loses a condition, a number or an exception, it keeps the longer one and tells you why.

| | technical-writing-ste | [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) | "Plain English" prompt | Readability apps |
|---|---|---|---|---|
| Written for | Human readers | AI agents reading agent output | Anyone | Anyone |
| Writes new text from a goal (author mode) | Yes | No, rewrites only | Yes | No |
| Guidance for each format: procedures, API reference, emails, release notes, error messages | Yes, five formats | Two modes by content type | No | No |
| Names the STE rule behind each change | Yes | Yes | No | No |
| Keeps every fact, condition and number, and flags trade-offs | Yes | Yes | No | No |
| WARNING, CAUTION and NOTE as Issue 9 defines them | Yes | Not covered | No | No |
| Keeps the greeting and closing in emails | Yes | Not covered | Varies | No |
| Removes structural habits of AI writing (stated takeaways, unnamed references, epilogues) | Yes, with the basis for each fix | No | No | No |
| Deterministic linter | No | Yes | No | Yes |

**It is written for people under pressure.** The developer reading your API docs during an outage. The colleague acting on your incident email in their second language. The user staring at an error message. Each format gets its own rules: one action per step in a procedure, one meaning per row in an API table, the action at the top of an email.

**It removes what a model adds.** A model writing docs adds structure that no STE rule names: the closing line that says why the feature matters, "follow industry best practices" with no standard named, the opener before the first fact, the cheerful paragraph after the result. Research on AI writing (StoryScope, COLM 2026) found that these habits sit in the structure and survive a word-level edit. The skill names each one with the rule or the format guidance it breaks and removes it. It does not do the opposite either: it never adds asides or variety to make technical text "sound human," because in STE, consistency is the specification.

**It knows where it does not belong.** Ask it to punch up a landing page and it says no. STE is literal on purpose, and flattening persuasive copy would ruin it.

If your reader is another agent and you want a linter in CI, [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) is the better fit. This skill started from it.

## Two modes

- **Rewrite mode:** you give it existing text. It returns a before/after table that names the rule for each change, then a clean version.
- **Author mode:** you describe a goal. It writes finished text in the target style, with no comparison table. For example: numbered steps for a procedure, a normal email with a greeting and a closing, or a short error message.

The skill selects the mode from your request. It formats the output for the content type.

## What is inside

```
technical-writing-ste/
├── SKILL.md                     # the skill: modes, core rules, guidance for each format, process
├── CHANGELOG.md                 # version history
├── references/
│   ├── writing-rules.md         # the nine ASD-STE100 Issue 9 rule sections (paraphrased) + sources
│   └── model-habits.md          # structural habits that AI adds to technical text, and the basis for each fix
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
