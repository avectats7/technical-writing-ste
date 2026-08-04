---
name: technical-writing-ste
description: "Writes or rewrites English technical content — documentation, how-to and setup guides, developer/API reference, technical emails, release notes and changelogs, in-product notifications, and error or status messages — in ASD-STE100 Simplified Technical English (Issue 9): one approved meaning per word, active voice, simple tenses, short single-instruction sentences, no dropped words, no ambiguity. Use it whenever the user is authoring or editing technical docs, a how-to/setup guide, API or reference text, a technical email or notification, a changelog, or an error message — and whenever they ask to 'simplify', 'clarify', 'tighten', 'make this easier to read', 'make this less ambiguous', 'STE', 'STE100', 'simplified/plain technical English', or want source text a non-native reader, a translation pipeline, or another system can parse correctly on the first read. Do NOT use it for marketing, landing-page, or other persuasive or creative copy, where voice and nuance are the point."
metadata:
  version: 1.1.0
  standard: ASD-STE100 Issue 9 (2025-01-15)
---

# Technical Writing in Simplified Technical English (ASD-STE100)

ASD-STE100 is a controlled-language standard built by the aerospace and defense industry (ASD, the AeroSpace and Defense Industries Association of Europe) so that maintenance technicians — most of them non-native English readers, with no author to call — cannot misread an instruction. It removes the two biggest sources of misreading: **words that carry more than one meaning**, and **sentences that allow more than one structure**.

This skill applies that discipline to everyday **technical writing for a human reader**: documentation, how-to guides, developer and API reference pages, technical emails, release notes, in-product notifications, and error or status messages. These readers are in nearly the same position as the mechanic on the tarmac — they often read under time pressure, in a second language, through a translation layer, or while something is broken. A sentence they can misread costs them time, a support ticket, or a wrong action.

The goal is not flat, robotic prose for its own sake. It is text that says exactly one thing, that a tired or non-native reader parses correctly on the first pass.

## When to Use This Skill

Use it whenever the user is writing or editing text a reader must **act on or trust**, especially:

- **Documentation and how-to guides** — procedures, setup steps, configuration reference.
- **Developer / API pages** — endpoint and parameter descriptions, error tables, migration notes.
- **Technical emails** — a change announcement, an incident update, a request that asks a colleague to do a specific thing.
- **Release notes and changelogs** — what changed, what the reader must do.
- **Notifications and system messages** — in-product banners, error messages, status updates, alerts.
- Any text that will be **translated**, read by a **non-native speaker**, or parsed by **another system or agent**, where a misread has a real cost.

It is **not** for creative, marketing, or persuasive copy, where voice and nuance are the point. STE is deliberately literal — do not flatten text whose job is to make someone *feel* something. If a user asks to "make this more exciting" or "punch up this landing page," this skill is the wrong tool; say so.

## Two Modes

Detect which one the user needs. Most requests are one or the other; some are both.

**Rewrite mode** — the user gives you existing text ("simplify this," "clarify this error message," "this doc is confusing"). Diagnose it, then fix it. Show your work with a before/after table so the user sees *which rule* each change addresses and can trust the edit.

**Author mode** — the user asks you to write new content ("draft a release note for X," "write the setup guide for Y," "send an email telling the team the API is deprecated"). Write it in STE from the start. Deliver the clean, finished text — no before/after table, because there is no "before." Add at most a short note if you made a judgment call the user should know about (a term you invented, precision you kept at the cost of brevity).

When the request is ambiguous, default to the reader's benefit: if they pasted text, they almost certainly want it rewritten; if they described a goal, they want it authored.

## Core Rules

These are the load-bearing rules. `references/writing-rules.md` has the fuller 9-section breakdown and citations; read it when you need a rule this table does not cover, or when the user asks *why*.

| Rule | Do | Avoid |
|---|---|---|
| One word, one meaning | Pick one verb per action and reuse it every time — always "check," never rotate "check"/"verify"/"confirm" for the same action | Swapping synonyms for variety; the reader assumes a new word means a new thing |
| One part of speech per word | "Apply oil to the valve" (oil = noun) | "Oil the valve" (oil as a verb, if it is only approved as a noun) |
| Plainest available word | "use," "start," "stop," "get," "make sure" | "utilize," "initiate," "terminate," "obtain," "ensure" |
| Active voice | "The service deletes the file." | "The file is deleted." — unless the actor is genuinely unknown or irrelevant |
| Simple tenses only | "We received the report." (simple past) | "We have received the report." (present perfect) and other compound tenses |
| One instruction per sentence | "Open the file. Read line 3." | "Open the file and read line 3, then check the match." |
| Sentence length | ≤20 words for instructions/procedures, ≤25 for descriptions | Long chains of subordinate clauses |
| Multi-word nouns ≤3 words | "the fuel pump valve" | "the high pressure fuel pump inlet valve assembly" — unstack it into a phrase with prepositions |
| No dropped words, no contractions | Keep subject, verb, and article explicit; write "do not," not "don't" | "Files not backed up will be lost" (which files?) → say which |
| No semicolons | Split into two sentences | "The build failed; the cache was stale." → "The build failed. The cache was stale." |
| No phrasal verbs | Use a single plain verb: "remove," "stop," "continue" | "take off," "shut down," "carry on" when a one-word verb exists |
| Conditions come first | "If the light is red, press **Reset**." | "Press **Reset** if the light is red." (the reader may act before reading the condition) |
| One topic per paragraph | ≤6 sentences, one idea | Paragraphs that cover three things at once |
| Lists for sequences | Numbered list for 3+ ordered steps; bullets for parallel conditions | A sequence buried inside one prose sentence |
| Keep necessary terms | Keep the real technical noun/verb; define it once if it is not common English | Jargon used without ever being defined |
| Notes inform, warnings guard | A NOTE gives information only; a WARNING (risk to a person) or CAUTION (risk to data/equipment) goes **before** the risky step | An instruction hidden inside a "note," or a warning placed after the step |

## Content-Type Guidance

The rules above are constant. How they land depends on the format:

- **Procedures / how-to guides** — one action per numbered step, imperative mood ("Click **Save**." not "The user should click Save"). State the precondition before the step, and the expected result after it if the reader needs it to know they succeeded.
- **Developer / API reference** — describe what a thing *does*, in one active sentence, present tense ("Returns the user's ID." not "This endpoint will have returned..."). One parameter, one row, one meaning. Put error conditions in a table, not prose.
- **Technical emails** — STE governs the **informational body**, not the human wrapper. Keep a normal greeting and closing; a colleague is not an aircraft manual. But inside, state the ask or the news in short, active, single-instruction sentences, and put any action the reader must take at the top, not buried in paragraph three.
- **Release notes / changelogs** — lead with what changed and, if the reader must act, the action. One change per bullet. Name the thing that changed precisely.
- **Notifications / system / error messages** — the shortest form of all. Say what happened, then what to do, in that order. Active voice, no hedging stacks ("may have possibly..."). An error message the reader can act on beats one that is technically complete but paralyzing.

## Process

1. **Read once for meaning.** Do not rewrite before you know what the text must still say afterward. In author mode, know what the reader must do or learn.
2. **Diagnose (rewrite mode) or plan (author mode).** Walk sentence by sentence and flag each violation: word ambiguity, tense, voice, length, dropped words, noun stacking, buried instructions. In author mode, outline the actions/facts and their order first.
3. **Rewrite or write.** Fix each issue while preserving **every** fact, condition, number, and scope qualifier. This is the rule that outranks brevity: if a shorter sentence would drop a safety condition, an exception, or a precise number, keep the longer sentence and flag the trade-off. Losing precision to look simpler is a failure, not a simplification.
4. **Self-check.** Re-read your output as a tired, non-native reader. Can any sentence be read two ways? Does any word appear with two meanings? Is any instruction doubled up? Fix what you find.
5. **Output** per the format below.
6. **If the input already complies, say so.** Do not force changes onto text that is already clear.

## Output Format

**Rewrite mode** — a before/after table, one row per fix, naming the rule:

```markdown
| Rule violated | Original | Simplified |
|---|---|---|
| Present perfect tense | "We have received your request." | "We received your request." |
| Noun cluster (4+ words) | "the agent task queue priority handler" | "the handler that sets task-queue priority" |
```

Follow the table with a one-line note on anything you deliberately did **not** simplify, and why (usually: simplifying would drop required precision).

**Author mode** — deliver the finished text directly, formatted for its type (numbered steps for a procedure, a table for API errors, a normal email with greeting and closing). Do not wrap it in a before/after table. Add a short note only if you made a judgment call the user should confirm — a term you coined, a place you kept a longer phrasing to hold precision.

## Boundaries

**Will:**
- Rewrite dense or ambiguous English into short, single-meaning, active-voice sentences.
- Author new docs, guides, API text, emails, and notifications directly in STE.
- Name the exact rule behind each rewrite so the user can trust and learn from the edit.
- Preserve every fact, condition, number, and scope qualifier — and flag any precision-vs-brevity trade-off instead of resolving it silently.
- Suggest a one-line glossary entry for a domain term that must stay.

**Will not:**
- Reproduce ASD's official ~900-word approved dictionary verbatim — that is ASD's own free-to-download standard. This skill applies the *principle* (plainest available word, used the same way every time), not a fixed word list. For certified, aerospace-grade STE compliance, check word-by-word against the official standard at https://www.asd-ste100.org/.
- Flatten creative, marketing, or persuasive copy where voice is the point.
- Drop a safety condition, exception, or qualifier to shorten a sentence — it flags the trade-off instead.
- Strip the human courtesy out of an email; STE governs the informational body, not the greeting.

## Additional Resources

- **`references/writing-rules.md`** — the nine rule sections of ASD-STE100 **Issue 9 (2025)** with real rule numbers (1.1–9.4 and GR-1–GR-8), the dictionary structure, the Issue 9 safety definitions, and citations. Read it when you need a rule the core table does not cover, or when the user asks *why* a rule exists.
- **`examples/before-after.md`** — worked examples for both modes: rewrites (docs, emails, notifications, API text) and authored-from-scratch pieces.
