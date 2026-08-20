# ASD-STE101 — Simplified Technical English for Software Development

**Status:** Unofficial extension, Issue 0.1, 2026-08-20.
**Not published, endorsed, or reviewed by ASD.** ASD-STE100 is the property of the
AeroSpace and Defence Industries Association of Europe. This document extends it; it
does not replace it, restate it, or reproduce its dictionary.

**Parent standard:** ASD-STE100 Issue 9 (January 2025) — 53 writing rules in 9 sections
(Part 1) and approximately 900 approved words (Part 2). You need the parent document to
apply this one; it is a free download from asd-ste100.org.

---

## 0. How to read this document

### 0.1 Citation of parent rules

This document cites ASD-STE100 rules **by content, never by number** — "STE's noun
cluster limit" rather than "STE Rule 2.1". Rule numbers move between issues; a wrong
number is worse than a description, because a reader cannot tell it is wrong.

New rules live in their own namespace, **S1.1** through **S9.n**, and are never confused
with ASD's. A conformance claim can therefore cite both in one sentence.

### 0.2 Rule format

Every rule has an identifier, a statement, and a **Reason**. A rule without a reason is
not enforceable, because nobody can tell what a borderline case should do. Examples use
STE's own two-column convention: **Not approved** / **Approved**.

### 0.3 Terms defined by this document

| Term | Definition |
|---|---|
| **Surface** | A category of text, defined in 0.4, that a rule applies to. Rules are scoped to surfaces because a rule that fits a docstring can break a commit subject line. |
| **Residue** | Any part of a text that refers to the act of writing it: the conversation that produced it, the change it was part of, its author, or the moment it was written. |
| **Anchor** | A permanent, external, resolvable reference: an issue identifier, a CVE identifier, an RFC number and clause, an upstream bug URL, a specification section. An anchor stays true when the code changes. |
| **Concept** | One thing in the problem domain that the code represents. Two identifiers naming one concept is a violation of S1.3, regardless of how good each name is on its own. |
| **Significant word** | One word in an identifier after splitting on case boundaries and separators, counting neither the leading verb nor a type suffix. `parse_user_account_settings` has three significant words: user, account, settings. |
| **Budget** | A hard upper limit, with its unit stated. Every budget in this document is given in a named unit — words, characters, or sentences — because the media differ in what they truncate. |

### 0.4 Surfaces

| ID | Surface | Contents |
|---|---|---|
| **A** | Code | Comments, docstrings, identifiers |
| **B** | Repo prose | Commit messages, pull request descriptions, architecture decision records, code review comments |
| **C** | Product text | End-user documentation, user interface strings, error messages, log messages |
| **D** | Specs and prompts | Requirements, design documents, agent and model instructions |
| **E** | Responses | Prose written by an agent back to a human in a working session |

Surface C is the surface ASD-STE100 already covers. The existing 53 rules apply there
essentially unchanged, and this document adds only what software media impose:
placeholders, truncation, and character budgets. Surfaces A, B, D, and E are outside the
parent standard's scope, and are where this document does most of its work.

### 0.5 Conformance

A conformance claim MUST name the surfaces it covers: "Conforms to ASD-STE101 on
surfaces A and B." An unqualified claim of conformance is not valid.

Conformance on any surface requires conformance to ASD-STE100 on that surface, as
modified by the declared exceptions in section S9 and extended by the Software Annex in
Part 2.

The keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be
interpreted as described in RFC 2119 and RFC 8174, and carry that meaning only when
capitalised.

---

# Part 1 — Writing rules

## S1. Words and vocabulary

### S1.1 — The Software Annex extends the approved dictionary

Words in the Software Annex (Part 2 of this document) are approved words, with the
meaning and part of speech given there, in addition to the ASD-STE100 dictionary.

**Reason:** software's highest-traffic verbs — *call*, *return*, *run*, *set*, *build*,
*commit*, *cache*, *mount*, *fork* — are precisely the polysemous words a controlled
language must pin down. Without the annex, the first line of any technical sentence
about software is already unwritable.

### S1.2 — One meaning, one part of speech

An annex entry has exactly one approved meaning and one approved part of speech, and its
rejected alternatives are listed with it. This is ASD-STE100's own dictionary rule,
applied to the annex.

**Reason:** the rule is the entire mechanism of the parent standard. An annex that
allowed two meanings per word would import the ambiguity it exists to remove.

### S1.3 — One name per concept

Across a project, one concept has exactly one approved identifier. Synonyms for that
concept are rejected forms and MUST NOT appear in code, comments, commits, or
documentation.

| Not approved | Approved |
|---|---|
| `user`, `account`, and `principal` used for one concept in one service | `user` everywhere; `account` and `principal` registered as rejected forms |

**Reason:** this is the software form of "one word, one meaning". Naming drift is the
most expensive ambiguity in a codebase, because it is invisible in any single file and
only shows up when two engineers, or an agent, reason about the same object under two
names and conclude they are different objects.

### S1.4 — The term registry

A project claiming conformance on surface A MUST keep a term registry: a file recording
each approved concept name, its one-sentence definition, and its rejected alternatives.
A new concept name MUST be registered before, or in the same change as, its first use.

**Reason:** ASD-STE100 is a rule book *and* a dictionary, and the dictionary is the
larger half. A registry is what makes S1.3 checkable rather than a matter of taste, and
it is the artifact a new contributor — or a model with no memory of the last session —
reads to write consistent code on day one.

### S1.5 — Rejected vague words

The following MUST NOT be used in any surface: *handle*, *process*, *manage*, *support*,
*leverage*, *utilize*, *stuff*, *thing*, *various*, *appropriate*, *proper*, *robust*,
*powerful*, *seamless*, *simply*, *just*, *easily*, *obviously*, *basically*,
*of course*, *as you know*.

| Not approved | Approved |
|---|---|
| The service handles the request. | The service validates the request and writes it to the queue. |
| Simply set the flag. | Set the flag. |

**Reason:** two distinct faults. *Handle*, *process*, and *manage* name no operation —
they occupy the position of a verb while carrying none of a verb's information, and they
survive review because they read as technical. *Simply*, *just*, *obviously*, and *of
course* assert that the reader should already have understood, which is false for the
reader who needed the sentence, and reads as condescension in every localisation.

### S1.6 — Abbreviations

An abbreviation MUST be expanded at its first use in each document, and MUST NOT be
invented for a project's own concepts. Abbreviations established by the language or
platform (`id`, `url`, `http`, `io`) are technical names and need no expansion.

**Reason:** the parent standard requires that every word be readable by a non-native
speaker. A project-local abbreviation is unreadable by everyone who has not yet read the
code that defines it, which is the population the document is for.

---

## S2. Identifiers

### S2.1 — Approved leading verbs for functions

A function or method name begins with a verb from the approved verb set in Part 2, used
with the meaning given there. The distinctions are normative, not stylistic:

| Verb | Approved meaning |
|---|---|
| `get` | Return a value already held in memory. Performs no input/output and mutates nothing. |
| `load` | Read data from outside the process — disk, network, database — into memory. |
| `create` | Construct a new object in memory. |
| `build` | Produce an artifact from source or from parts. |
| `delete` | Destroy permanently. |
| `remove` | Take out of a collection. The object continues to exist. |

| Not approved | Approved |
|---|---|
| `getUser()` that queries the database | `loadUser()` |
| `removeAccount()` that erases the row | `deleteAccount()` |

**Reason:** this is the direct port of STE's approved-verb rule, and it prevents a real
class of defect rather than a style complaint. `getUser()` that silently performs a
network call is how an N+1 query reaches production: every caller reads the name as free
and cheap. The `delete`/`remove` distinction is the same fault with the blast radius
reversed.

### S2.2 — Identifier length budget

An identifier MUST contain no more than **four significant words** (unit: words, as
defined in 0.3).

**Reason:** ASD-STE100 caps noun clusters at three nouns, which is unachievable for
domain identifiers — `user_account_settings_manager` is four before the codebase has any
real complexity. Four is the smallest cap that admits ordinary domain nouns while still
catching the identifier that has become a sentence. See the declared exception in S9.

### S2.3 — Boolean names state the true case

A boolean identifier reads as a proposition that is true when the value is true:
`is_ready`, `has_children`, `accepts_input`. Negated names (`is_not_ready`,
`disable_cache`) MUST NOT be used.

**Reason:** a negated boolean forces the reader to evaluate a double negative at every
call site — `if not is_not_ready` — which is the ambiguity the parent standard's
one-instruction-per-sentence rule exists to prevent, transposed into an expression.

---

## S3. Comments and docstrings

This section carries the extension's core requirement. Rules S3.1 and S3.2 are the two
that matter most on surface A.

### S3.1 — Comments are timeless

A comment MUST be true of the code as it stands, read by someone who has no knowledge of
how the code came to be. It MUST NOT contain residue, as defined in 0.3.

Specifically banned in a comment: first and second person (*we*, *I*, *you*, *let's*);
reference to the change itself (*now*, *new*, *changed to*, *updated*, *previously*,
*was*, *instead of*, *this fix*); reference to the request (*as requested*, *per your
suggestion*, *as discussed*); diff markers (`# NEW`, `# CHANGED`, `# --- added ---`);
and self-reference by the author, human or model.

| Not approved | Approved |
|---|---|
| `# Now we retry on timeout as you asked` | `# Retries on timeout. The upstream gateway drops idle connections at 30s.` |
| `# Changed from a list to a set for speed` | `# Membership is tested once per row, so the container must be O(1).` |
| `# NEW: handles the empty case` | *(delete the comment; the empty case is visible in the code)* |
| `# TODO(claude): check this` | `# TODO(#812): confirm the timeout matches the gateway setting.` |

**Reason:** a comment is permanent and the conversation is not. A comment that narrates a
change is false the moment the next change lands, and it is unverifiable immediately —
the reader cannot see the previous version, the request, or the person addressed, so the
sentence carries no information they can act on and no way to tell whether it is still
true. Conversational residue is also how session state leaks into a repository, where it
becomes indistinguishable from a real instruction to the next reader.

### S3.2 — A comment must add information the code does not carry

A comment MUST supply at least one of: intent, constraint, invariant, unit, range,
reason, or a warning about a non-obvious consequence. A comment that restates what the
code says is a violation and MUST be deleted, not reworded.

| Not approved | Approved |
|---|---|
| `i += 1  # increment i` | *(delete)* |
| `# Loop over the users` before `for user in users:` | *(delete)* |
| `timeout = 30` | `timeout = 30  # seconds; must stay below the gateway's 35s cutoff` |

**Reason:** the parent standard's method is the deletion of words that carry no
information, and restatement is the software form of that noise. It needs to be a
violation rather than a preference because "add more comments" otherwise always reads as
an improvement — this is the single most common thing a model adds to a file it is asked
to clean up, and every restated line raises the cost of the next read while lowering the
average trustworthiness of the comments around it.

### S3.3 — Anchors are permitted, and preferred, for non-obvious code

A comment MAY reference an anchor, as defined in 0.3, when the code exists for a reason
that is not visible in the code.

| Not approved | Approved |
|---|---|
| `# Workaround for that bug we hit last week` | `# Workaround for upstream bug curl/curl#11412: HTTP/2 upload stalls above 8 MB.` |
| `# Required by the spec` | `# RFC 7231 §6.5.1: a malformed request line MUST return 400, not 404.` |

**Reason:** an anchor is the one kind of external reference that does not rot, and for
deliberately strange code it is usually the only place the reason exists at all.
Removing it would push the maintainer toward "simplifying" the workaround and
reintroducing the defect.

### S3.4 — Docstring summary line

The first line of a docstring is one sentence of no more than **15 words** (unit: words)
stating what the function does. It uses the third person present (`Returns the user…`)
or the imperative (`Return the user…`), consistently within a file, and MUST NOT repeat
the function's own name.

**Reason:** the summary line is what appears in generated documentation, editor tooltips,
and completion previews, all of which truncate. Fifteen words is the budget that survives
those media. Repeating the name — `load_user(): Loads the user` — spends the most visible
line in the docstring on the one thing the reader can already see.

### S3.5 — Parameters carry units and ranges

Where a parameter has a unit, a range, or an accepted set of values, the docstring MUST
state it, in the field convention already used by the file.

```
:param timeout: Seconds to wait for the first response byte. Range 1 to 300.
:param mode: One of "strict", "lenient". Any other value raises ValueError.
:return: The decoded payload, or None when the response body is empty.
:raises TimeoutError: The server sent no byte within ``timeout`` seconds.
```

**Reason:** an unqualified number is the most common defect-carrying ambiguity in an
interface — `timeout=30` has been read as milliseconds by every engineer who has ever
read it as seconds. This rule is the software instance of the parent standard's
requirement that a quantity always carry its unit.

---

## S4. Length budgets

Every budget below is a hard upper limit with its unit named. Where ASD-STE100 already
sets a limit, its number is used unchanged.

| Surface | Item | Unit | Budget |
|---|---|---|---|
| C | Procedural sentence | words | 20 *(ASD-STE100)* |
| C | Descriptive sentence | words | 25 *(ASD-STE100)* |
| C | Paragraph | sentences | 6 *(ASD-STE100)* |
| A | Comment line, including indentation | characters | 80 |
| A | Docstring summary | words | 15 |
| B | Commit subject | characters | 50 target, 72 maximum |
| B | Commit body line | characters | 72 |
| C | Error message | words | 25 total, across at most 2 sentences |
| C | Log message text, excluding structured fields | words | 12 |
| C | User interface string, source English, fixed container | characters | 60 |
| E | Response paragraph | sentences | 4 |

**Reason for character budgets:** a word count is the wrong unit wherever the medium
truncates on characters. `git log --oneline`, the GitHub commit list, a terminal at
default width, and a fixed-width button all cut mid-word, so a 20-word rule silently
permits a subject line that displays as an ellipsis.

**Reason for the 60-character interface string:** translated text is reliably longer than
English, and German and Finnish commonly run 30% to 40% longer. A source string that
exactly fills its container in English is already broken in the second locale shipped.

**Reason for the 4-sentence response paragraph:** it is the length at which a reader
scanning in a terminal can still find the sentence they need without re-reading the
block.

---

## S5. Repo prose

### S5.1 — Commit subject: imperative, timeless, budgeted

The subject line is one imperative sentence naming the change, within the budget in S4,
with no trailing full stop. It is subject to S3.1: no residue.

| Not approved | Approved |
|---|---|
| `Fixed the issue you mentioned` | `Reject upload requests above 8 MB` |
| `Updated some stuff in the parser` | `Parse quoted field names in the CSV header` |
| `As discussed, refactor` | `Extract retry logic into RetryPolicy` |

**Reason:** the residue problem is worse here than in comments, because the commit
message is the only surviving record of intent once the conversation is gone. "Fixed the
issue you mentioned" is unreadable in `git log`, unsearchable by anyone who was not in
the room, and useless during a bisect — which is precisely when it is read.

### S5.2 — Commit body: why, not what

The body states the reason for the change, the constraint it satisfies, or the
consequence a reader must know. It MUST NOT enumerate the diff. One change per sentence.

**Reason:** the diff is already in the commit, rendered better by every tool that will
ever display it. The reason is not recorded anywhere else, and it is the only thing the
reader of a five-year-old commit actually needs.

### S5.3 — One logical change per commit

**Reason:** this is the parent standard's one-instruction-per-sentence rule at the
granularity of history. A commit with two unrelated changes cannot be described by a
conforming subject line, cannot be reverted without collateral, and defeats bisection.

### S5.4 — Review comments name the code, not the author

A code review comment addresses the code. It MUST NOT use the second person for
attributing a fault.

| Not approved | Approved |
|---|---|
| You forgot to close the file. | The file is not closed when `parse` raises. |

**Reason:** the second person converts an observation about code into an assertion about
a person, which changes what the reader has to respond to. The approved form is also more
precise, because it states the condition under which the fault occurs.

---

## S6. Product text

ASD-STE100 applies unchanged to surface C. These rules cover only what software media add.

### S6.1 — Placeholders take no article, adjective, or pronoun

Refer to the surrounding grammatical role explicitly.

| Not approved | Approved |
|---|---|
| Enter the `<name>`. | Enter the account name in the `name` field. |
| Set `<option>` to a valid `<value>`. | Set the `option` parameter to an approved value. |

**Reason:** the substituted text is unknown at writing time, so any article, number, or
gender agreed with the placeholder is wrong in some substitution, and unfixable in
translation.

### S6.2 — Error messages: condition, cause, action

An error message states what failed, why, and what the reader must do, in that order,
within the budget in S4. It names no internal identifier the reader cannot act on.

| Not approved | Approved |
|---|---|
| Error: null pointer in UserSvc.doProc() | The upload failed because the file is larger than 8 MB. Send a smaller file. |
| Something went wrong. | The server did not respond within 30 seconds. Try again in a few minutes. |

**Reason:** this is a direct port of the parent standard's safety-instruction rule, which
requires the condition first and then the command. An error message is read by someone
who is already blocked and under stress, which is the same reading condition a warning in
a maintenance manual is written for. A stack frame in the message tells that reader
nothing they can act on, and hides the one sentence that could.

### S6.3 — Log messages: fixed text plus structured fields

The text of a log message is constant. Every variable goes into a structured field, never
into the sentence.

| Not approved | Approved |
|---|---|
| `log.warn(f"User {id} failed login {n} times from {ip}")` | `log.warn("login attempt rejected", user_id=id, attempts=n, source_ip=ip)` |

**Reason:** log lines are grepped and aggregated. Interpolated prose defeats both — the
message becomes unique per event, so it cannot be counted, alerted on, or grouped, and a
free-text `ip` inside a sentence cannot be indexed as an address.

---

## S7. Requirements and specifications

### S7.1 — Normative keywords are RFC 2119

MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY carry their RFC 2119 meanings, and only when
capitalised, per RFC 8174. *Shall*, *will*, *has to*, and *needs to* MUST NOT be used
normatively.

**Reason:** RFC 2119 is already a controlled vocabulary built on the parent standard's
own principle — a closed word set, one meaning each — and it is understood across the
industry. *Shall* versus *should* is exactly the distinction non-native readers report
losing, which is the failure ASD-STE100 exists to prevent.

### S7.2 — Behavioural requirements use EARS patterns

A requirement about system behaviour uses one of the five patterns of the Easy Approach
to Requirements Syntax (EARS), in EARS clause order:

| Pattern | Form |
|---|---|
| Ubiquitous | The `<system>` MUST `<response>`. |
| Event-driven | WHEN `<trigger>`, the `<system>` MUST `<response>`. |
| State-driven | WHILE `<state>`, the `<system>` MUST `<response>`. |
| Optional feature | WHERE `<feature is included>`, the `<system>` MUST `<response>`. |
| Unwanted behaviour | IF `<trigger>`, THEN the `<system>` MUST `<response>`. |

**Reason:** EARS is a controlled language with the same origin, the same motive, and the
same method as the parent standard — a small keyword set and a fixed clause order,
constraining English rather than replacing it. Defining native patterns instead would
fragment a convention that already has tool support and recognition.

### S7.3 — One requirement per statement

A requirement contains exactly one MUST. Conjunctions joining two obligations MUST be
split.

**Reason:** this is the parent standard's one-instruction-per-sentence rule. A
requirement with two obligations cannot be marked as passed or failed, so it cannot be
tested, which makes it not a requirement.

---

## S8. Responses

This section governs surface E: prose an agent writes back to a human during a working
session. It is normative for a conforming agent.

### S8.1 — Conclusion first

The first sentence states the answer, the result, or the finding. Reasoning, evidence,
and caveats follow it.

**Reason:** the reader is deciding what to do next, and often stops after one line. A
response that reconstructs the path to the answer before stating it forces every reader
to pay the full cost of the search.

### S8.2 — No filler openers

A response MUST NOT open with an assessment of the question, an announcement of intent,
or an acknowledgement. Banned: *Great question*, *Certainly*, *I'd be happy to*, *Let me
help you with that*, *I'll go ahead and*.

**Reason:** the opener occupies the position S8.1 reserves for the answer, and it is
where the reader's attention is highest. Announcing an action that is about to be taken
anyway also duplicates information the tool output already carries.

### S8.3 — One instruction per sentence

**Reason:** the parent standard's rule, unchanged. A sentence carrying two instructions
is followed halfway more often than it is followed twice.

### S8.4 — No stacked hedging

State the confidence once, in a definite form: "This is untested", "I did not verify
this", "This is a guess". Stacked qualifiers — *it might possibly be that perhaps* — MUST
NOT be used.

**Reason:** stacked hedges do not communicate a degree of uncertainty; they communicate
none, because they are used identically for a near-certainty and a guess. One explicit
statement is both shorter and actually informative.

### S8.5 — Every symbol is defined at first use

A variable, symbol, abbreviation, subscript, or coined term is defined where it first
appears, with its unit and type. A definition given in an earlier message does not count
as defined. One name per concept, per S1.3 — a word and a symbol MUST NOT be used
interchangeably for one thing.

**Reason:** an undefined symbol makes the result unverifiable. The reader cannot tell
whether the reasoning is right and cannot reuse the number, so a response containing one
is worse than no response, which at least does not consume trust.

### S8.6 — Distinguish verified from assumed

A statement about what the code does MUST distinguish what was executed or read from what
is inferred. Where something was not checked, say so.

**Reason:** the reader has no way to tell the two apart from the text alone, and the cost
of the confusion is asymmetric: an assumption presented as a finding is acted on
directly, and is usually discovered only after it has been built on.

### S8.7 — Report outcomes faithfully

If a test failed, say so and show the output. If a step was skipped, say so. If work is
complete and verified, say so plainly, without hedging.

**Reason:** the value of every other rule in this section depends on this one. A summary
that softens a failure makes the whole surface unreliable, because the reader must then
verify everything independently.

---

## S9. Declared exceptions to ASD-STE100

Each exception names the parent rule it relaxes, the surface it applies to, and its
reason. Nothing is relaxed silently.

| Parent rule relaxed | Surface | Relaxation | Reason |
|---|---|---|---|
| Noun cluster limit of three nouns | A | Identifiers may contain up to four significant words (S2.2) | Domain identifiers reach four nouns before a codebase has real complexity; three would make the rule ignored rather than obeyed |
| The `-ing` form is not an approved verb form | A, C, D | The `-ing` form is approved when it is the established name of the thing: *logging*, *caching*, *encoding*, *string*, *garbage collection* | These are technical names, not verb forms; no approved synonym exists, and inventing one would break every existing interface |
| The semicolon is not permitted | A, C, D | Permitted inside code, code spans, and code blocks | It is language syntax, not punctuation, and the text is not the author's to change |
| Do not omit the article, subject, or verb to shorten a sentence | B, C | Articles MAY be omitted in commit subject lines and log message text | Both are hard character budgets (S4) in a telegraphic register that every reader of them already expects; the prose body of both remains subject to the parent rule |
| Approved dictionary only | all | Extended by the Software Annex, Part 2 | S1.1 |
| Prefer the active voice | C | The passive is permitted in an error message where the active would require naming an internal component the reader cannot act on | S6.2 forbids exposing internal identifiers; "The file was rejected" beats naming a class the user has no access to |

Anything not listed here is not relaxed. Where this document is silent, ASD-STE100 governs.

---

# Part 2 — Software Annex (dictionary)

Format follows the parent dictionary: one approved meaning, one part of speech, with
rejected alternatives. **v** = verb, **n** = noun, **adj** = adjective.

## Verbs of execution and data flow

| Word | PoS | Approved meaning | Not approved / use instead |
|---|---|---|---|
| call | v | Start the execution of a function or method | invoke, fire, trigger, hit, kick off |
| return | v | Give a value back to the caller | give back, hand back, produce |
| run | v | Execute a program or process | fire up, spin up, kick off |
| get | v | Return a value already in memory; no input/output, no mutation | fetch (for in-memory), retrieve, grab, pull |
| load | v | Read data from outside the process into memory | fetch, pull down, grab, hydrate |
| save | v | Write data from memory to durable storage | persist, flush (unless naming a buffer operation), dump |
| set | v | Assign a value to a variable, field, or option | configure, adjust, tweak, put |
| create | v | Construct a new object in memory | instantiate, spin up, make, new up |
| build | v | Produce an artifact from source or from parts | compile (unless naming compilation), assemble, generate |
| parse | v | Convert text into a structured representation | read (for parsing), interpret, digest |
| validate | v | Test input against a rule and reject what fails | verify, check, sanity check |
| verify | v | Confirm that a result matches an expectation | validate, confirm, double-check |
| send | v | Transmit data to another process or system | push, fire off, submit (unless naming a form action) |
| delete | v | Destroy permanently | remove, drop, kill, nuke, wipe |
| remove | v | Take out of a collection; the object continues to exist | delete, drop, pull out |
| update | v | Change the value of something that already exists | modify, mutate, tweak, patch (unless naming HTTP PATCH) |
| commit | v | Make a change permanent (version control and transactions alike) | land, ship, finalize |
| deprecate | v | Mark for future removal while keeping it working | sunset, retire, phase out, kill |
| raise | v | Signal an error condition to the caller | throw (unless it is the language's own keyword), emit, bubble up |
| catch | v | Receive a raised error and take control | handle, trap, swallow |
| retry | v | Repeat an operation after a failure | re-attempt, try again (as a verb phrase) |
| cache | v | Store a copy for faster later access | memoize (unless naming the technique), buffer |
| enable | v | Put into an operating state | turn on, switch on, activate, flip on |
| disable | v | Take out of an operating state | turn off, switch off, deactivate, kill |

## Nouns

| Word | PoS | Approved meaning | Not approved / use instead |
|---|---|---|---|
| parameter | n | The declared name in a function signature | argument, arg, input |
| argument | n | The value passed at a call site | parameter, param |
| type | n | The classification of a value | class (unless naming a class construct), kind |
| instance | n | One object of a given type | object (where instance is meant), item |
| field | n | A named member holding data | property, attribute, member, slot |
| fault | n | The defect in the source code | bug, error, issue, problem |
| error | n | The incorrect internal state produced by a fault | bug, failure, issue |
| failure | n | The observable deviation from required behaviour | error, bug, crash, outage |
| request | n | One message sent to a service | call (as a noun), hit |
| response | n | One message returned by a service | reply, result (where response is meant) |
| timeout | n | The limit, in seconds, on how long an operation may wait | deadline, cutoff, TTL |
| retry | n | One repeated attempt after a failure | re-attempt, redo |
| cache | n | The storage holding copies for faster access | buffer, store |
| dependency | n | A component that this component requires | requirement, package (where dependency is meant) |

Note on `fault`, `error`, and `failure`: the three are distinct and MUST NOT be
interchanged. A fault in the code produces an error in the state, which may become a
failure that a user observes. Collapsing them is what produces a bug report that cannot
be reproduced, because the reporter saw a failure and the engineer looked for a fault.

## Adjectives

| Word | PoS | Approved meaning | Not approved / use instead |
|---|---|---|---|
| idempotent | adj | Produces the same result when applied more than once | safe to retry, repeatable |
| asynchronous | adj | Returns before the operation is complete | async (in prose), non-blocking, deferred |
| required | adj | Must be supplied; there is no default | mandatory, needed, necessary |
| optional | adj | May be omitted; a default applies | nullable (unless naming nullability), non-required |
| deprecated | adj | Marked for future removal; still working | legacy, obsolete, old |

## Rejected words, all surfaces

*handle*, *process* (v), *manage*, *support*, *leverage*, *utilize*, *stuff*, *thing*,
*various*, *appropriate*, *proper*, *robust*, *powerful*, *seamless*, *simply*, *just*,
*easily*, *obviously*, *basically*, *of course*, *as you know*, *should be fine*,
*works now*. Reason: S1.5.

---

## Open items for Issue 0.2

1. **Language bindings.** Rules S2.1 and S2.3 assume a naming convention that PEP 8, Go,
   and Java express differently. An annex per language is needed.
2. **Approved verb set completeness.** The Part 2 verb list covers common operations
   only. It needs entries for concurrency (*lock*, *acquire*, *release*, *block*),
   lifecycle (*start*, *stop*, *close*, *shut down*), and serialisation.
3. **Tooling.** None of this is machine-checked yet. S3.1, S3.2, S1.5, S4, and S5.1 are
   mechanically checkable and are the natural first ruleset.
4. **Registry format.** S1.4 requires a term registry but does not specify its schema.
