# Examples: Rewrite Mode and Author Mode

These illustrate the skill in use. Part 1 shows the core STE rules on small, classic cases. Part 2 shows **rewrite mode** on real technical-writing formats. Part 3 shows **author mode**: content written in STE from scratch. All examples are original or paraphrased illustrations, not quotes from the ASD standard or any real system.

---

## Part 1: The Rules, on Small Cases

| Rule | Before | After | Why |
|---|---|---|---|
| One meaning per word | "Verify the config, then confirm the build, then check the deploy." | "Check the config. Check the build. Check the deploy." | Three near-synonyms make the reader ask whether they mean three different actions. One verb, used consistently, removes the question. |
| Plainest word | "Utilize the CLI to initiate the migration." | "Use the CLI to start the migration." | "Utilize"/"initiate" add formality, not meaning. |
| Precise verb meaning | "Follow the safety steps." | "Obey the safety steps." | "Follow" can mean "come after" or "obey." Pick the unambiguous one. |
| Simple tense | "We have received your log files." | "We received your log files." | Present perfect adds a second parse ("received, and still relevant?") that simple past avoids. |
| One instruction per sentence | "Open the config and set the port, then restart the service and check the logs." | "Open the config. Set the port. Restart the service. Check the logs." | Four actions in one sentence hide the order and let the reader skip a step. |

---

## Part 2: Rewrite Mode

Each example shows what the skill produces: a before/after table naming the rule, then a one-line note on anything left unsimplified.

### Example A: Developer / API reference

**Before:**
> This endpoint will attempt to return the user object, and in the event that the user cannot be found a 404 will be returned, though it should be noted that a malformed request may instead result in a 400 being surfaced to the caller.

**After:**

| Rule violated | Original | Simplified |
|---|---|---|
| Sentence length / multiple facts | 45-word sentence carrying three outcomes | Split into three sentences, one outcome each |
| Passive voice, unclear actor | "a 404 will be returned" | "the endpoint returns 404" |
| Compound tense / hedging | "will attempt to return," "may instead result in" | present-tense statements of what it does |

> **Result:** "Returns the user object. If the user does not exist, returns 404. If the request is malformed, returns 400."
> Nothing left unsimplified. All three status codes and their conditions are preserved.

### Example B: Error / notification message

**Before:**
> An error may have occurred while processing your request due to a possible mismatch in the expected data format, which could be caused by an outdated client version.

**After:**

| Rule violated | Original | Simplified |
|---|---|---|
| Passive + unclear actor | "an error may have occurred" | "The request failed." |
| Stacked hedges | "may have occurred," "possible," "could be caused" | direct statements |
| Two claims in one sentence | error + cause fused | separated into cause and action |

> **Result:** "The request failed. The data format did not match what the server expected. Update your client. An outdated client is the most common cause."
> Kept "most common cause" because the original claimed likelihood, not certainty; dropping it would overstate the diagnosis.

### Example C: Technical email

**Before:**
> Hi team — just wanted to flag that we've been noticing that the reporting service has occasionally been timing out under load, and it would probably be good if someone could take a look at the connection pooling config at some point when there's a chance, as it may be related.

**After:**

| Rule violated | Original | Simplified |
|---|---|---|
| Buried action | The actual ask sits in the middle of a 55-word sentence | Action moved to its own line, up front |
| Compound tense / hedging | "we've been noticing," "has occasionally been timing out" | simple past/present |
| Vague scope | "someone," "at some point" | name the owner and the trigger |

> **Result (body only; greeting/closing kept):**
> "The reporting service times out under load. Please review the connection-pooling config. It is the likely cause. Can you look this week?"
> Kept "likely cause" (not "the cause") because the original was a hypothesis, not a confirmed diagnosis.

### Example G: Release note with model habits

**Before:**
> In today's fast-moving development landscape, reliable authentication has never been more important. We've been thinking a lot about how to make token handling easier for you. That's why we've updated our token refresh flow to follow industry best practices. Refresh tokens now expire after 30 days of inactivity. This ensures a more secure and seamless experience for all of our users. We hope you love this improvement, and as always, let us know what you think!

**After:**

| Rule violated | Original | Simplified |
|---|---|---|
| Model habit: atmospheric opener (content-type guidance) | "In today's fast-moving development landscape..." | Deleted. The note starts with the change. |
| Model habit: narrated thinking, present perfect (Rule 3.2) | "We've been thinking a lot about..." | Deleted. |
| Model habit: vague allusion (precision rule) | "follow industry best practices" | "follows [standard and section]". If the team cannot name one, delete the clause |
| Contraction, present perfect (Rules 4.2, 3.2) | "That's why we've updated our token refresh flow" | Replaced with a statement in the simple present of what the flow does |
| Model habit: stated takeaway (persuasive claim, no fact) | "This ensures a more secure and seamless experience..." | Deleted. |
| Model habit: epilogue | "We hope you love this improvement..." | Deleted. |
| Missing action for the reader (release-note guidance) | (none) | Flagged. The original does not say what the reader must do |

> **Result:** "Refresh tokens now expire after 30 days without use. The token refresh flow follows [standard and section]."
> Kept "30 days" and the inactivity condition exactly. Two items need the team: the name of the standard (for example, RFC 6749, section 6, if that is the one the change implements), and the action that clients must take, if any. The skill does not invent either one.

---

## Part 3: Author Mode

Here the user asked for **new** content. There is no "before," so the output is the finished text, formatted for its type, with no comparison table.

### Example D: Prompt: "Write setup steps for enabling the webhook"

> **Enable the webhook**
>
> 1. Open **Settings > Integrations**.
> 2. Click **Add webhook**.
> 3. In **Payload URL**, enter the URL of your endpoint.
> 4. Select the events that trigger the webhook.
> 5. Click **Save**.
>
> The webhook is now active. The service sends a test event. If your endpoint returns 200, the setup is correct.

*One action per step, imperative mood, the success signal stated at the end so the reader knows they finished correctly.*

### Example E: Prompt: "Draft a release note: we're deprecating the v1 auth API, removed in December"

> **Deprecation: v1 authentication API**
>
> The v1 authentication API is now deprecated. We remove it on **1 December 2026**. After that date, v1 requests fail with 410.
>
> **What you must do:** Move to the v2 authentication API before 1 December 2026. See the [migration guide] for the steps.

*Leads with the change, states the hard date twice (once as the removal, once as the deadline for action), and puts the required action under a clear label.*

### Example F: Prompt: "Write the error message for when an upload exceeds the size limit"

> "This file is too large. The maximum size is 25 MB. Compress the file or split it, then upload it again."

*Says what happened, gives the exact limit, and gives two concrete ways to recover, in three short active sentences.*

---

## How to Read These Examples

Part 1 shows the rules the skill is built on. Part 2 shows the transfer to real formats in rewrite mode, always naming the rule so the user can trust the edit. Example G shows the model habits from `references/model-habits.md`: the opener, the narrated thinking, the vague allusion, the stated takeaway and the epilogue. Part 3 shows the same discipline applied while authoring. The reader gets short, single-meaning, active-voice text whether the skill is fixing prose or producing it. In every case the test is the same: can a tired, non-native reader act on this correctly on the first read?
