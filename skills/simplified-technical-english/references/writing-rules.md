# ASD-STE100 writing rules

The standard organizes its writing rules into nine sections. This file follows
that structure and states each rule in plain language, with the reasoning and
with STE / non-STE example pairs.

**On rule numbers:** section numbers (1–9) are stable across editions. Rule
numbers within a section have shifted between issues — for example, the article
rule sat in Section 2 in Issue 7 and moved to Section 4 in Issue 9. The numbers
below are given for navigation. If you are citing a rule in an audit, a
certification submission, or a review comment that someone will act on, check
the number against the official specification first.

## Contents

1. [Words](#1-words)
2. [Noun phrases](#2-noun-phrases)
3. [Verbs](#3-verbs)
4. [Sentences](#4-sentences)
5. [Procedural writing](#5-procedural-writing)
6. [Descriptive writing](#6-descriptive-writing)
7. [Safety instructions](#7-safety-instructions)
8. [Punctuation and word counts](#8-punctuation-and-word-counts)
9. [Writing practices](#9-writing-practices)
10. [General recommendations](#general-recommendations)

---

## 1. Words

### 1.1 Use only approved words, technical names, and technical verbs

Every word must be one of three things: approved in the dictionary, a technical
name, or a technical verb from an approved category. There is no fourth
category. If a word is none of these, find an approved way to say it.

### 1.2 Use an approved word only as its approved part of speech

The dictionary fixes the part of speech. `oil` is a noun; you cannot oil a
hinge. `test` is a noun; you cannot test a circuit — you *do a test of* the
circuit.

| Not STE | STE |
|---|---|
| Oil the bearing. | Apply oil to the bearing. |
| Test the connection. | Do a test of the connection. |
| Access the config file. | Get access to the configuration file. |

This rule feels pedantic until you notice how many English words silently flip
between noun and verb, and how much of a reader's parsing effort goes into
resolving which one is meant.

### 1.3 Use an approved word only with its approved meaning

The most consequential rule in the standard, and the one most often broken by
writers who think they are already writing simply. English words carry meaning
clusters; STE assigns each word exactly one.

| Word | Approved meaning | Not this |
|---|---|---|
| `follow` | come after | obey, comply with |
| `since` | from a time in the past | because |
| `as` | in comparison | because, while |
| `while` | during the time that | although, whereas |
| `once` | one time | when, after |
| `about` | on the subject of / approximately | around, moving |
| `just` | exactly | only, recently |

See `dictionary.md` for the full restricted-meaning list.

### 1.4 Use only approved forms of verbs and adjectives

Comparatives and superlatives are restricted. Prefer `more` and `most` with the
adjective over irregular forms where the dictionary requires it, and never coin
an adjective from a noun that the dictionary does not license.

### 1.5–1.6 Technical names

A word outside the dictionary is permitted only when it is a technical name, or
part of one. Technical names cover things like:

- Parts, assemblies, tools, and materials
- Circuits, systems, and locations
- Standard numbers, codes, and designations
- Quantities, dimensions, and units
- Names of people, places, and organizations
- Computer processes, applications, and interface elements

### 1.7 Do not use technical names as verbs

`Torque the fastener` → `Tighten the fastener to the specified torque.`
`Interface the module with the bus` → `Connect the module to the bus.`

### 1.8–1.11 Choosing technical names

- Use names already approved in your company, industry, or subject field.
  Inventing a clearer name that nobody else uses is not clarity.
- When you have a choice, pick the short, familiar one.
- No regional terms, slang, or in-house jargon.
- **Never use two names for one thing.** Elegant variation is a virtue in prose
  and a defect here. If it is `the auth token` in step 2, it is not `the bearer
  credential` in step 5. A reader who sees two names will look for two things.

### 1.12 Technical verbs

Verbs outside the dictionary are permitted when they belong to an approved
technical-verb category — manufacturing processes, shop-floor operations, and
computer processes and applications. The computing category is what makes STE
workable for software documentation; see `software-english.md`.

### 1.13 Do not use technical verbs as nouns

`Do a rebuild of the index` → `Rebuild the index.`

### 1.14 Use American English spelling

Unless a contract or official directive says otherwise.

---

## 2. Noun phrases

### 2.1 No more than three nouns in a row

Noun stacks force the reader to guess which noun modifies which. Three is the
ceiling; two is better.

| Not STE | STE |
|---|---|
| runway light approach system | approach system for the runway lights |
| user authentication token refresh failure | failure to refresh the authentication token |
| database connection pool exhaustion alert | alert for an empty database connection pool |

### 2.2 Break long noun clusters with prepositions, hyphens, or a definition

Three ways out, in order of preference:

1. **Rewrite with prepositions.** Usually clearest.
2. **Hyphenate the modifier group** when the cluster is a genuine unit:
   `left-hand drive shaft`.
3. **Define it once and reuse the name** when the cluster is an established
   term you cannot dissolve. State the full form on first use, then use the
   short name consistently.

---

## 3. Verbs

### 3.1–3.2 Use only the approved verb forms

Five forms, and nothing else:

| Form | Example |
|---|---|
| Infinitive | `to install` |
| Imperative | `Install the filter.` |
| Simple present | `The valve opens.` |
| Simple past | `The test failed.` |
| Simple future | `The system will restart.` |
| Past participle **as an adjective** | `the damaged seal`, `the seal is damaged` |

### 3.3 The past participle is an adjective, not half a tense

`the connection is closed` is legal — `closed` describes the connection.
`the connection has been closed` is not — that is a compound tense.

### 3.4 No compound or complex tenses

No present perfect, past perfect, future perfect, or progressive.

| Not STE | STE |
|---|---|
| The engine has been removed. | The engine was removed. |
| The pump had failed before the alarm sounded. | The pump failed. Then the alarm sounded. |
| The system is monitoring the temperature. | The system monitors the temperature. |

The progressive is the one that slips through most often in software writing —
"the service is listening on port 8080" reads as neutral description but is a
compound tense. `The service listens on port 8080.`

### 3.5 No `-ing` forms except inside technical names

Gerunds and present participles are out. `Landing gear` and `string` are fine —
they are names. `Before installing the module` is not.

| Not STE | STE |
|---|---|
| Before installing the module, remove power. | Before you install the module, remove power. |
| Cleaning the filter increases flow. | If you clean the filter, the flow increases. |
| Use the remaining fuel. | Use the fuel that remains. |

### 3.6 Active voice in procedures — no exceptions

The reader must know who acts. Passive instructions hide the actor and read as
description rather than command, which is how steps get skipped.

| Not STE | STE |
|---|---|
| The bolt should be removed. | Remove the bolt. |
| Power must be disconnected before servicing. | Disconnect the power before you do maintenance. |
| The config file is then updated. | Update the configuration file. |

### 3.7 Active voice in descriptive writing wherever you can

Passive is permitted in descriptive text in two cases only: the agent is
genuinely unknown, or the agent is irrelevant and naming it would mislead.

Permitted: `The seal was damaged during transport.` (nobody knows by whom)
Not permitted: `The temperature is measured by the sensor.` →
`The sensor measures the temperature.`

---

## 4. Sentences

### 4.1 Keep sentences short

- **Procedural sentences: 20 words maximum.**
- **Descriptive sentences: 25 words maximum.**

These are ceilings. Aim well below them. A procedure whose average step runs 12
words is easier to follow than one that averages 19 and never breaches 20.

### 4.2 Do not drop words to shorten sentences

Articles, relative pronouns, and prepositions are load-bearing. Removing them
is the fastest way to manufacture ambiguity while appearing to comply with the
length rule.

| Not STE | STE |
|---|---|
| Remove bolt and washer. | Remove the bolt and the washer. |
| Check value returned by function. | Check the value that the function returns. |
| Ensure valid token present. | Make sure that a valid token is present. |

Note the second example. Without `that`, `Check the value returned by the
function` is briefly parseable as an instruction to check a value, returned by
some function, to someone. English readers recover fast. Non-native readers and
parsers do not.

### 4.3 Use vertical lists for complex material

When a sentence carries more than about three coordinated items, or when
conditions branch, break it out vertically. Introduce the list with a complete
sentence and a colon. Keep list items parallel in grammatical form.

### 4.4 Use connecting words to show the relationship between sentences

STE's short sentences can read as disconnected. Connectives are the repair.
Prefer the plain ones: `then`, `but`, `also`, `therefore`, `if`, `because`,
`after`, `before`.

The relationship must be explicit. Two adjacent short sentences with no
connective invite the reader to infer causation that may not exist.

### 4.5 Keep articles and demonstratives

`the`, `a`, `an`, `this`, `these`, `that`, `those`. Telegraphic style is banned
outright, including in titles and warnings where the temptation is strongest.

---

## 5. Procedural writing

### 5.1 Use the imperative

Start the step with the verb. The subject is the reader and does not need
stating.

`You should now press the reset button` → `Press the reset button.`

### 5.2 One instruction per sentence

Two instructions share a sentence only when the actions are simultaneous.

| Not STE | STE |
|---|---|
| Remove the cover and disconnect the battery, then drain the tank. | Remove the cover. Disconnect the battery. Then drain the tank. |
| Push and hold the button. | Push the button and hold it. *(simultaneous — one sentence is correct)* |

### 5.3 Put the condition before the instruction

The reader must know whether a step applies before they read what it asks.

`Push the reset button if the red light is on.` →
`If the red light is on, push the reset button.`

This is not a style preference. A reader scanning steps under time pressure acts
on the verb and may never reach the trailing condition.

### 5.4 Give each step its own number, and keep steps in sequence

Number sequential steps. Do not bury a second action in a sub-clause. If a step
has a sub-sequence, indent and number it.

### 5.5 Distinguish steps from notes

A note gives information; a step demands action. Keep them visually and
grammatically distinct — a note that reads like an imperative will be performed.
Put notes after the step they qualify. Put warnings and cautions *before* it
(see Section 7).

---

## 6. Descriptive writing

### 6.1 One topic per paragraph

### 6.2 Paragraphs: 6 sentences maximum

### 6.3 Vary sentence length within the caps

Uniform short sentences produce a staccato that is genuinely harder to read
than moderate variety. Vary length; keep every sentence under the cap.

### 6.4 Use the simple present for general truths and normal operation

`The pump supplies fuel to the engine.` Not `will supply`, not `is supplying`.

### 6.5 Put new information at the end of the sentence

Start with what the reader already knows; finish with what is new. This is what
makes consecutive short sentences feel like a chain rather than a list.

Weak: `A checksum failure causes the retry.`
Better: `The retry occurs because the checksum fails.` — when the retry is the
known topic and the checksum is the new fact.

### 6.6 Keep the writing sequence logical

Chronological for processes, general-to-specific for descriptions,
outer-to-inner for physical assemblies. Choose one and hold it.

---

## 7. Safety instructions

### 7.1 Warning, caution, note — and the difference

- **Warning:** a hazard that can injure or kill a person.
- **Caution:** a hazard that can damage equipment or data.
- **Note:** information that helps, with no hazard.

Never soften a warning into a caution, and never dress a note as a warning. A
document that over-warns trains its readers to skip warnings.

### 7.2 Put the safety statement before the step it protects

After is too late. This is the single most important rule in this section.

### 7.3 State the hazard, then the consequence, then the avoidance

Write warnings as short commands. Give the hazard first so the reader can stop.

| Not STE | STE |
|---|---|
| Damage to the equipment can occur if the power is not disconnected first, so be careful. | **CAUTION:** Disconnect the power before you remove the cover. If you do not disconnect the power, the board can be damaged. |
| Be careful of the hot surface. | **WARNING:** Do not touch the exhaust manifold. The manifold is hot and can burn you. |

Keep the warning itself to what the reader must do and why. Background belongs
elsewhere.

---

## 8. Punctuation and word counts

### 8.1 Use punctuation to help the reader, not to join thoughts

Punctuation clarifies structure. It is not a device for packing two sentences
into one.

### 8.2 Hyphens

Use hyphens to bind modifier groups so the reader parses them as a unit:
`high-pressure valve`, `read-only file`. Do not hyphenate after an adverb
ending in `-ly`.

### 8.3 Do not use the slash `/` to mean "and" or "or"

`and/or` is banned. State which one you mean.

`Check the voltage and/or the current.` →
`Check the voltage. If necessary, also check the current.`

### 8.4 Colons and dashes

A colon introduces a list or an explanation. A dash sets off a parenthetical.
Use both sparingly — each one is a place the reader must hold state.

### 8.5 Parentheses

Acceptable for references, cross-references, and units. Not for qualifying
content the reader needs. If it matters, it goes in a sentence.

### 8.6 Counting words

For the sentence-length limits, count:

- Titles, placards, and quoted text as one word each
- Numbers, part numbers, and codes as one word each
- Hyphenated compounds as one word

### 8.7 Do not use abbreviations that are not defined

Define on first use. Do not invent abbreviations for convenience. Do not use an
abbreviation in a warning.

---

## 9. Writing practices

### 9.1 Prefer the simple construction

Where two legal constructions exist, use the shorter and more direct one.

### 9.2 Be consistent

Consistent vocabulary, consistent step format, consistent naming, consistent
order of information across parallel sections. Inconsistency reads as
significance.

### 9.3 Write for the reader you actually have

Assume the reader is competent in the subject and not fluent in English, is
reading under time pressure, and may enter the document at any point.

### 9.4 Apply the rules evenly

A document that is rigorous in section 3 and loose in section 7 is worse than a
consistently moderate one, because the reader cannot calibrate how much to
trust the wording.

---

## General recommendations

The standard closes with recommendations that are not numbered rules but carry
real weight:

- **Vary sentence length and paragraph length** within the limits.
- **Use a table when the content is a table.** Prose that enumerates
  parameter-value pairs should be a table.
- **Illustrate.** A cross-reference to a figure beats three sentences of spatial
  description.
- **Use inclusive language.** Avoid gendered defaults; avoid terms with
  discriminatory history where a neutral technical term exists.
- **Avoid the possessive form** where a prepositional phrase is clearer:
  `the output of the sensor`, not `the sensor's output`.
- **Do not use humor, idiom, metaphor, or cultural reference.** They do not
  translate, and readers who miss them cannot tell they missed something.
