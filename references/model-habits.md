# Model Habits That STE Also Removes

ASD-STE100 controls words and sentences. It does not name the structural habits that language models bring to a text. This file names them, because a model that writes technical content adds them by default. Some break an STE rule. The others break this skill's own format guidance, and the table says which is which.

## Where the habits come from

StoryScope (Russell, Rajendhran, Pham, Iyyer and Wieting, COLM 2026, arXiv:2604.03136v6) compared 61,608 stories: for each of 10,272 prompts, one published human story and one story from each of five models (Claude Sonnet 4.6, GPT-5.4, Gemini 3 Flash, DeepSeek V3.2 and Kimi K2.5). With word choice and style held out, the structure of the stories alone separated human from AI writing at 93.2% macro-F1. When the surface artifacts were removed from 278 Gemini stories, the structural classifier still detected them at 93.9%, against 95.5% before the edit.

The corpus is fiction. Technical text is not fiction. Many of the habits the paper found in AI fiction (explicit statements, a single track, closure) are requirements in STE, so they stay. This file takes only the habits that a model adds to technical content and that this skill must remove. It does not quote the paper's percentages to a user as proof. Name the habit, not the statistic.

## The habits to remove

| Habit | What the model does in technical text | Basis for the fix | Fix |
|---|---|---|---|
| The stated takeaway | It ends a section with a sentence that explains why the content matters. "This ensures a seamless experience for your users." "With these steps, you are ready to build with confidence." | No STE rule names it. It is a persuasive claim inside technical text, and this skill does not write persuasive copy. It carries no instruction and no fact. | Delete it. If the reader needs a result, give the result: "The webhook is now active." |
| The vague allusion | It refers to an authority without a name. "Follow industry best practices." "See the documentation for more details." "As recommended by security experts." | No STE rule names it. It breaks the skill's precision rule (keep every fact, name the changed item precisely): the reader cannot find or check the reference. | Name the reference: the standard and its number (RFC 6749, section 4.1), the page title, the version. If there is no real reference, delete the clause. |
| The atmospheric opener | It opens with context the reader did not ask for. "In today's API-driven world, authentication matters more than ever." | The content-type guidance: start with what changed or what to do. Rule 6.5 (one topic in each paragraph) also applies when the opener is a second topic. | Start with the fact or the first action. |
| The body and the senses | It renders a technical problem as a feeling or a sensation. "We know how frustrating a failed deploy can feel." "The dashboard hums along quietly." | Rule 1.1 (clear words with one meaning): a metaphor has two readings. Also the boundary on creative text. | State the event and the action. In an incident email, a plain apology is correct: "We are sorry. The service was unavailable for 42 minutes." |
| Narrated thinking | It narrates the writer's thinking before the content. "We have been thinking a lot about how to make migrations easier." | Rule 3.2 (no present perfect) and the content-type guidance for release notes. | Give the change: "Migrations now run in one command." |
| The epilogue | It adds a closing paragraph after the content is complete. "We hope you enjoy these improvements! Let us know what you think." "And that's it! You're all set." | No STE rule names it. The content-type guidance ends a procedure on the expected result, and Rule 9.4 (same style in all of the document) rules out a change of register at the end. The success signal is required; the cheer is not. | Keep the expected result. Cut everything after it, except a support contact if the reader needs one. |
| The front-loaded history | In a technical email, it rebuilds history that the reader already has. "As you know, we migrated to v2 last quarter, and since then..." | The content-type guidance: the action goes at the top. | Put the request first. Put the history at the bottom, under a heading, only if a new reader will need it. |

## What does not transfer

The paper also lists habits that human writers use more than models. In STE text, these are errors, not improvements. Do not add them.

- **A second thread, an aside or a digression.** STE Rule 6.5: one topic in each paragraph.
- **Time jumps and delayed disclosure.** Procedures are linear on purpose. A precondition comes before the step (Rule 5.4). A warning comes before the risk.
- **Ambiguity, open endings and ambivalence.** STE removes ambiguity. That is its reason to exist.
- **Variety of structure across a set.** The anti-AI rule for prose says to vary the shape of a set of pieces. In technical writing, the opposite is correct. A set of error messages, release notes or API pages must use the same terms and the same structure every time (Rule 9.4). Consistency is the specification.
- **Direct address and asides to the reader.** Use the imperative for steps. Do not add a wink.
- **Emotion labels.** A procedure has no emotional register. An incident email can contain one plain apology. Nothing more.

Explicit statements, closure and a single track are requirements in STE, not tells. A model that writes clear STE is doing its job. The habits in the table above are different: each one adds a word, a sentence or a paragraph that carries no instruction and no fact.

## The check

Run it in step 4 of the process ("Check your output"). A yes is a fix.

1. Does a section end with a sentence that explains why the content matters, instead of a result or the next step?
2. Does any sentence point to "best practices," "the documentation," "experts" or "industry standards" without a name, a number or a link?
3. Does the text open with context before the first fact or the first action?
4. Does it describe a technical event as a feeling, a sound, a light or a mood?
5. Does it narrate the writer's thinking before the change?
6. Is there a paragraph after the expected result that gives no instruction and no fact?
7. In an email, does the history come before the request?

## Source

Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer and John Wieting. "StoryScope: Investigating idiosyncrasies in AI fiction." Published as a conference paper at COLM 2026. arXiv:2604.03136v6 (10 August 2026). Code and data: https://github.com/jenna-russell/storyscope

The paper measured fiction. This file maps the findings to technical writing. Any error in the mapping belongs to this skill.
