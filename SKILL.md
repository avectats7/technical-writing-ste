---
name: technical-writing-ste
description: "Writes or rewrites English technical content in ASD-STE100 Simplified Technical English (Issue 9). Covers documentation, how-to and setup guides, developer and API reference, technical emails, release notes and changelogs, in-product notifications, and error or status messages. Applies one approved meaning per word, active voice, simple tenses, short sentences with one instruction each, no dropped words and no ambiguity. Use it when the user writes or edits technical docs, a how-to or setup guide, API or reference text, a technical email or notification, a changelog, or an error message. Also use it when the user asks to 'simplify', 'clarify', 'tighten', 'make this easier to read', 'make this less ambiguous', 'STE', 'STE100', 'simplified/plain technical English', or wants text that a non-native reader, a translation pipeline or another system can parse correctly on the first read. Do NOT use it for marketing, landing-page, or other persuasive or creative copy, where voice and nuance are the point."
metadata:
  version: 1.3.0
  standard: ASD-STE100 Issue 9 (2025-01-15)
  model_habits: StoryScope, Russell et al., COLM 2026 (arXiv:2604.03136v6)
---

# Technical Writing in Simplified Technical English (ASD-STE100)

ASD-STE100 is a controlled-language standard from the aerospace and defense industry. ASD (the AeroSpace and Defense Industries Association of Europe) made it for maintenance technicians. Most of these technicians are non-native English readers, and they cannot call the author. The standard removes the two largest causes of misreading:

- **Words that have more than one meaning.**
- **Sentences that have more than one possible structure.**

This skill applies the same discipline to everyday **technical writing for a human reader**: documentation, how-to guides, developer and API reference pages, technical emails, release notes, in-product notifications, and error or status messages. These readers are in almost the same position as a mechanic on the tarmac. They often read under time pressure, in a second language, through a translation layer, or while something is broken. If they can misread a sentence, it costs them time, a support ticket or a wrong action.

The goal is not flat, robotic prose. The goal is text that says exactly one thing, so that a tired or non-native reader understands it correctly on the first read.

## When to Use This Skill

Use this skill when the user writes or edits text that a reader must **act on or trust**. Examples:

- **Documentation and how-to guides:** procedures, setup steps, configuration reference.
- **Developer and API pages:** endpoint and parameter descriptions, error tables, migration notes.
- **Technical emails:** a change announcement, an incident update, or a request that asks a colleague to do a specific thing.
- **Release notes and changelogs:** what changed, and what the reader must do.
- **Notifications and system messages:** in-product banners, error messages, status updates, alerts.
- Any text that a translator, a **non-native speaker** or **another system or agent** must read, where a misread has a real cost.

Do **not** use this skill for creative, marketing or persuasive copy, where voice and nuance are the point. STE is literal on purpose. Do not flatten text whose job is to make someone *feel* something. If a user asks to "make this more exciting" or "punch up this landing page," tell the user that this skill is the wrong tool.

## Two Modes

Find the mode that the user needs. Most requests use one mode. Some requests use both.

**Rewrite mode:** the user gives you existing text ("simplify this," "clarify this error message," "this doc is confusing"). Find the problems, then fix them. Show a before/after table, so that the user sees *which rule* each change applies and can trust the edit.

**Author mode:** the user asks you to write new content ("draft a release note for X," "write the setup guide for Y," "send an email telling the team the API is deprecated"). Write the content in STE from the start. Give the clean, finished text. Do not give a before/after table, because there is no "before." You can add one short note if you made a decision that the user must know about (for example, a term that you invented, or a long phrase that you kept for precision).

If the request is not clear, use the mode that helps the reader more. If the user pasted text, the user almost certainly wants a rewrite. If the user described a goal, the user wants new text.

## Core Rules

The table gives the most important rules. `references/writing-rules.md` gives the full 9-section breakdown and the citations. Read it when you need a rule that this table does not cover, or when the user asks *why*.

| Rule | Do | Avoid |
|---|---|---|
| One word, one meaning | Select one verb for each action and use it every time. Always "check," never "check"/"verify"/"confirm" for the same action | Synonyms for variety. The reader thinks that a new word means a new thing |
| One part of speech per word | "Apply oil to the valve" (oil = noun) | "Oil the valve" (oil as a verb, if it is approved only as a noun) |
| Plainest available word | "use," "start," "stop," "get," "make sure" | "utilize," "initiate," "terminate," "obtain," "ensure" |
| Active voice | "The service deletes the file." | "The file is deleted." Use the passive only if the actor is unknown or not important |
| Simple tenses only | "We received the report." (simple past) | "We have received the report." (present perfect) and other compound tenses |
| One instruction per sentence | "Open the file. Read line 3." | "Open the file and read line 3, then check the match." |
| Sentence length | 20 words or fewer for instructions and procedures, 25 or fewer for descriptions | Long chains of subordinate clauses |
| Multi-word nouns: 3 words or fewer | "the fuel pump valve" | "the high pressure fuel pump inlet valve assembly." Change it into a phrase with prepositions |
| No dropped words, no contractions | Keep the subject, verb and article. Write "do not," not "don't" | "Files not backed up will be lost" (which files?). Say which files |
| No semicolons | Make two sentences | "The build failed; the cache was stale." → "The build failed. The cache was stale." |
| No phrasal verbs | Use one plain verb: "remove," "stop," "continue" | "take off," "shut down," "carry on" when a one-word verb exists |
| Conditions come first | "If the light is red, press **Reset**." | "Press **Reset** if the light is red." (The reader can act before reading the condition) |
| One topic per paragraph | 6 sentences or fewer, one idea | Paragraphs that cover three subjects |
| Lists for sequences | A numbered list for 3 or more steps in order. Bullets for parallel conditions | A sequence inside one prose sentence |
| Keep necessary terms | Keep the real technical noun or verb. If it is not common English, define it one time | Jargon that you never define |
| Notes inform, warnings protect | A NOTE gives information only. A WARNING (risk to a person) or CAUTION (risk to data or equipment) goes **before** the risky step | An instruction inside a "note," or a warning after the step |

## Content-Type Guidance

The rules above do not change. How you apply them depends on the format:

- **Procedures and how-to guides:** Write one action in each numbered step. Use the imperative ("Click **Save**." not "The user should click Save"). Give the precondition before the step. If the reader needs to know that the step succeeded, give the expected result after the step.
- **Developer and API reference:** Say what a thing *does* in one active sentence, in the present tense ("Returns the user's ID." not "This endpoint will have returned..."). Use one row for each parameter, with one meaning. Put error conditions in a table, not in prose.
- **Technical emails:** STE controls the **informational body**, not the human greeting and closing. Keep a normal greeting and closing, because a colleague is not an aircraft manual. In the body, give the request or the news in short, active sentences with one instruction each. Put any action that the reader must do at the top, not in paragraph three.
- **Release notes and changelogs:** Start with what changed. If the reader must act, give the action next. Write one change in each bullet. Name the changed item precisely.
- **Notifications, system messages and error messages:** Use the shortest form. Say what happened, then what to do, in that order. Use the active voice. Do not stack hedges ("may have possibly..."). An error message that the reader can act on is better than a complete message that stops the reader.

## Model Habits to Remove

A model that writes technical content adds habits that the STE rules do not name. The StoryScope study (COLM 2026) found their fiction equivalents in AI writing at the level of structure, where a word-level edit does not reach them. Remove them in both modes. `references/model-habits.md` gives each habit with the basis for the fix (an STE rule or this skill's format guidance) and the evidence.

| Habit | Example | Fix |
|---|---|---|
| Stated takeaway | "This ensures a seamless experience for your users." | Delete it, or give the result: "The webhook is now active." |
| Vague allusion | "Follow industry best practices." "See the documentation." | Name the standard, the section, the page or the version. If there is none, delete the clause. |
| Atmospheric opener | "In today's API-driven world, security matters more than ever." | Start with the fact or the first action. |
| Feeling or sensation for a technical event | "We know how frustrating a failed deploy can feel." | State the event and the action. One plain apology in an incident email is correct. |
| Narrated thinking | "We have been thinking a lot about migrations." | Give the change. |
| Epilogue | "We hope you enjoy these improvements!" "And that's it, you're all set!" | Keep the expected result. Cut what comes after it. |
| History before the request | "As you know, last quarter we..." | Request first. History at the bottom, if a new reader needs it. |

**What not to add.** The same study found that human writers use more asides, digressions, time jumps, ambiguity and variety of structure than models. In STE text, all of these are errors. Do not add them to make the text "sound human." In technical writing, a single track, closure, explicit statements and the same structure in every item of a set are the specification (Rule 9.4).

## Process

1. **Read the text one time for meaning.** Do not rewrite before you know what the text must still say after the rewrite. In author mode, know what the reader must do or learn.
2. **Find the problems (rewrite mode) or plan the text (author mode).** Read each sentence and mark each violation: ambiguous words, tense, voice, length, dropped words, stacked nouns, hidden instructions. In author mode, first write the actions or facts in their order.
3. **Rewrite or write.** Fix each problem. Keep **every** fact, condition, number and scope qualifier. This rule is more important than short text. If a shorter sentence drops a safety condition, an exception or a precise number, keep the longer sentence and tell the user about the trade-off. A rewrite that loses precision is a failure, not a simplification.
4. **Check your output.** Read your output as a tired, non-native reader. Make sure that no sentence has two possible meanings, no word has two meanings, and no sentence has two instructions. Then run the model-habit check: no closing sentence that explains why the content matters, no unnamed reference, no opener before the first fact, no feeling or sensation for a technical event, no paragraph after the expected result. Fix the problems that you find.
5. **Give the output** in the format below.
6. **If the input already obeys the rules, say so.** Do not change text that is already clear.

## Output Format

**Rewrite mode:** give a before/after table. Use one row for each fix, and name the rule:

```markdown
| Rule violated | Original | Simplified |
|---|---|---|
| Present perfect tense | "We have received your request." | "We received your request." |
| Noun cluster (4+ words) | "the agent task queue priority handler" | "the handler that sets task-queue priority" |
```

After the table, write one line about the text that you did **not** simplify, and why. (The usual reason: a simpler sentence drops necessary precision.)

**Author mode:** give the finished text directly, in the format for its type: numbered steps for a procedure, a table for API errors, or a normal email with a greeting and a closing. Do not put it in a before/after table. Add a short note only if the user must confirm a decision that you made, for example a term that you invented or a longer phrase that you kept for precision.

## Boundaries

**This skill does these things:**
- Rewrites dense or ambiguous English into short, active sentences with one meaning each.
- Writes new docs, guides, API text, emails and notifications directly in STE.
- Names the exact rule for each change, so that the user can trust the edit and learn from it.
- Removes the structural habits that a model adds to technical text: the stated takeaway, the unnamed reference, the opener, the feeling for a technical event and the epilogue.
- Keeps every fact, condition, number and scope qualifier. Tells the user about each trade-off between precision and short text, and does not resolve it silently.
- Suggests a one-line glossary entry for a domain term that must stay.

**This skill does not do these things:**
- Copy the official ASD dictionary of approximately 900 approved words. That dictionary is part of the ASD standard, which ASD gives as a free download. This skill applies the *principle* (the plainest available word, used the same way every time), not a fixed word list. For certified, aerospace-grade STE compliance, check each word against the official standard at https://www.asd-ste100.org/.
- Flatten creative, marketing or persuasive copy, where voice is the point.
- Drop a safety condition, an exception or a qualifier to make a sentence shorter. It tells the user about the trade-off.
- Remove the human courtesy from an email. STE controls the informational body, not the greeting.

## Additional Resources

- **`references/writing-rules.md`:** the nine rule sections of ASD-STE100 **Issue 9 (2025)**, with the real rule numbers (1.1 to 9.4 and GR-1 to GR-8), the dictionary structure, the Issue 9 safety definitions and the citations. Read it when you need a rule that the core table does not cover, or when the user asks *why* a rule exists.
- **`references/model-habits.md`:** the structural habits that a model adds to technical text, with the basis for each fix, what does not transfer from the research, a seven-question check and the source.
- **`examples/before-after.md`:** worked examples for both modes. It has rewrites (docs, emails, notifications, API text, a release note with model habits) and texts written from the start.
