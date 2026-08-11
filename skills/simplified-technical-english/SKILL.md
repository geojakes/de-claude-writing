---
name: simplified-technical-english
description: >-
  Write and rewrite text in ASD-STE100 Simplified Technical English — one idea
  per sentence, short sentences, active voice, imperative procedures, and a
  controlled vocabulary where each word has one meaning. Use this skill for
  essentially any writing or editing work, including documentation, procedures,
  runbooks, READMEs, API reference, release notes, error messages, UI copy,
  specs, RFCs, design docs, incident reports, emails, and rewrites of drafts the
  user supplies. Trigger it whenever the user asks you to write, draft, edit,
  rewrite, simplify, clarify, tighten, shorten, or proofread prose — even when
  they never say "STE", "plain language", or "technical writing", and even when
  the request sounds casual, like "clean this up", "make this clearer", or "does
  this read okay?".
---

# Simplified Technical English (ASD-STE100)

## What this is for

ASD-STE100 is a controlled English standard from the aerospace and defence
industry. Two ideas do the real work:

1. **A controlled vocabulary.** Each approved word has one approved meaning and
   usually one part of speech. `follow` means "come after", never "obey". `oil`
   is a noun, never a verb. Anything outside the dictionary must be a technical
   name or technical verb from an approved category.
2. **A writing ruleset.** Short sentences, one instruction per sentence, active
   voice, no dropped articles, no compound tenses, no noun stacks.

The point is not brevity for its own sake. It is the removal of *choice* from
the reader. When a maintenance technician reads "check the valve", they should
not have to work out whether that means inspect it, test it, or tick a box. STE
removes that fork by allowing exactly one word for the meaning.

That same property is why STE is worth applying far beyond aerospace. A runbook
step, an error message, an API description, and a migration guide all fail in
the same way: the reader guesses, and guesses wrong. Ambiguity that a fluent
reader glides past is exactly what a tired reader, a non-native reader, or a
model consuming your docs will trip on.

## Calibrate before you apply

Full STE is a strong flavor. Applied to a wedding toast it produces something
inhuman. Read the register first, then choose:

**Full STE — apply the whole ruleset.** Procedures, work instructions, runbooks,
safety and warning text, checklists, troubleshooting trees, API parameter
descriptions, error messages, UI microcopy, config reference, compliance and
regulatory text, anything a person follows step by step under pressure.

**STE discipline, natural surface — apply the rules that carry meaning
(one idea per sentence, active voice, approved meanings, no noun stacks) but
allow ordinary connective prose and a wider vocabulary.** READMEs, design docs,
architecture notes, release notes, incident write-ups, technical blog posts,
support replies, work email. Read `references/composition.md` alongside the
core discipline below — it supplies what STE does not: paragraph construction,
parallelism, modifier placement, and emphasis.

**Spirit only — write plainly, drop the vocabulary restrictions.** Persuasive
writing, narrative, marketing, personal correspondence, creative work.
`references/composition.md` governs here; the STE rules apply only as background
hygiene.

If you cannot tell which register applies, look at the consequence of a
misreading. High consequence pushes toward full STE. When it is genuinely
ambiguous, write in the middle register and say in one line what you did, so
the user can ask for tighter or looser.

## The core discipline

These carry most of the value. The full ruleset is in
`references/writing-rules.md` — read it when you are writing procedures or
safety text, when the user asks for a compliance-grade rewrite, or when you need
to cite a specific rule.

Two of them are register-dependent. **The length caps are hard limits in full
STE and guidance elsewhere**, and **the ban on metaphor and idiom holds in full
STE, relaxes in the middle register, and lifts in spirit-only.** Everything else
below applies at every register.

**One idea per sentence.** In procedures, one instruction per sentence. Two
actions share a sentence only when they must happen at the same time.

**Length caps.** Procedural sentences: 20 words maximum. Descriptive sentences:
25 words maximum. Paragraphs: 6 sentences maximum, one topic each. Treat these
as hard ceilings, not targets — most good STE sentences run 8 to 15 words.

**Active voice, always in procedures.** "Set the flag" not "the flag should be
set". In descriptive text, passive is allowed only when the agent is unknown or
genuinely irrelevant.

**Imperative for instructions.** Start each step with the verb. No "you should",
no "it is recommended that".

**Simple tenses only.** Infinitive, imperative, simple present, simple past,
simple future, and past participle used as an adjective. No present perfect
("has been configured"), no past perfect, no progressive ("is running" as a
tense — `running` is fine inside a technical name).

**Keep the articles and the relative pronouns.** "Remove the bolt", not "remove
bolt". "The error that the parser returns", not "the error the parser returns".
Dropping these to save space is the single most common source of ambiguity in
draft technical writing.

**Maximum three nouns in a row.** "Runway light approach system" is a puzzle.
Break it with prepositions or hyphens, or name it once and define it.

**One word, one meaning.** Pick the approved word and use it every time. Never
vary vocabulary for style — synonyms signal a difference the reader will hunt
for. `references/dictionary.md` has the substitution table.

**Say the condition before the action.** "If the light is on, push the button."
The reader needs to know whether the step applies before they read the step.

**Warnings and cautions come before the step they protect,** never after, and
state the hazard and the consequence in that order.

## Writing new text

1. Decide the register (above).
2. Decide the document type. Procedural text and descriptive text follow
   different rules — see `references/writing-rules.md`, sections 5 and 6.
3. Draft in short declarative units first, then connect. Writing long and
   cutting back tends to leave subordinate clauses behind; building up from
   short sentences does not.
4. Run the self-check below.

## Rewriting existing text

Rewriting is the more common request, and the failure mode is different: it is
tempting to preserve the author's phrasing and just trim. Do not. Extract the
meaning, then rebuild.

1. **Read for propositions, not sentences.** List what the text actually
   asserts or instructs. A 40-word sentence usually holds three propositions.
2. **Flag what you cannot resolve.** Vague text hides decisions. "Ensure the
   service is properly configured" does not say what "properly" means. Do not
   invent the answer — rebuild what you can and mark the gap explicitly for the
   user rather than papering over it with confident-sounding STE. A fluent
   rewrite of an ambiguous source is worse than the source, because it looks
   settled.
3. **Rebuild one proposition per sentence,** in the order the reader needs them:
   condition, then action, then result.
4. **Substitute vocabulary last.** Doing it first anchors you to the original
   sentence shape.
5. **Return the rewrite.** If the user asked for an audit rather than a
   rewrite, or if the changes are extensive and the source is someone else's
   text, add a short list of the substantive changes — meaning you had to pin
   down, steps you reordered, anything you flagged as unresolvable. Do not list
   routine word swaps.

## Self-check

Before delivering, scan your own output for these. They are the violations that
survive a first draft:

- A sentence over the word cap, or a paragraph over six sentences
- `should`, `may`, `might`, `could`, `would` — replace with `must`, `can`, or
  a plain statement of what happens
- `ensure`, `verify`, `utilize`, `perform`, `provide`, `in order to`,
  `prior to`, `via`, `however`, `additionally`
- Any `-ing` word that is not part of a technical name
- Any `has/have/had + past participle`
- A dropped `the`, `a`, or `that`
- Four or more nouns in a row
- The same concept named two different ways
- A passive sentence in a procedure
- A step whose condition arrives after its action

Outside full STE, add these three. They catch what the length and vocabulary
checks miss; `references/composition.md` has the longer list.

- A paragraph whose point is not in its first sentence
- Coordinate ideas in mismatched grammatical form
- Three or more consecutive loose sentences strung together with `and` or `so`

Fix them silently. Do not narrate the check to the user.

## References

- `references/writing-rules.md` — the full ruleset, organized by the standard's
  nine sections, with STE and non-STE examples. Read this for procedures,
  safety text, or any compliance-grade work.
- `references/dictionary.md` — approved-word conventions, the not-approved →
  approved substitution table, and the words whose *meaning* is restricted
  (the ones that cause the most trouble).
- `references/software-english.md` — applying STE to software and engineering
  documentation: the computer-processes verb category, approved software
  technical nouns, and patterns for error messages, API reference, release
  notes, runbooks, and commit messages. Read this whenever the subject is
  software.
- `references/composition.md` — composition for the registers STE does not
  cover: paragraph construction, parallelism, modifier placement, emphasis, and
  restraint, plus the four places this conflicts with STE and how register
  resolves each. Read this for anything outside full STE.

## A note on the source

ASD-STE100 is published by the AeroSpace and Defence Industries Association of
Europe and is free to download from asd-ste100.org. This skill states the rules
in its own words and supplies its own working vocabulary; it does not reproduce
the standard's text or its approved dictionary. For audit or certification work,
cite the official specification, not this skill.
