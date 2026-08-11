# Composition beyond the controlled language

ASD-STE100 optimizes for one thing: a reader under pressure must not have to
guess. It is indifferent to whether the prose is any good. That trade is correct
for a runbook and wrong for a design doc, and it leaves two of the three
registers in `SKILL.md` without a ruleset.

This file supplies one. It draws on the composition tradition of Strunk's
*Elements of Style* — paragraph construction, parallelism, emphasis, and
modifier placement — restated in its own words, with the parts that do not
survive scrutiny corrected rather than repeated.

**Read this file when the register is "STE discipline, natural surface" or
"spirit only."** In full STE, `writing-rules.md` governs and this file does not
apply.

## Contents

- [Already covered elsewhere](#already-covered-elsewhere)
- [The paragraph](#the-paragraph)
- [The sentence](#the-sentence)
- [Restraint](#restraint)
- [Where this conflicts with STE](#where-this-conflicts-with-ste)
- [Not actually rules](#not-actually-rules)
- [Self-check](#self-check)
- [A note on the source](#a-note-on-the-source)

---

## Already covered elsewhere

Four of the best-known principles are handled in more depth in the other
reference files. Use those; do not apply a second, weaker version from here.

| Principle | Read instead |
|---|---|
| Use the active voice | `writing-rules.md` §3.6–3.7 |
| Omit needless words | `dictionary.md`, "Phrases to dissolve" |
| Use definite, specific, concrete language | `dictionary.md` note on `appropriate` and `significant`; `software-english.md` traps table |
| Prefer the plain word to the ornate one | `dictionary.md` substitution table |

One correction while you are here. The classic treatment of the passive voice is
unreliable — it is well documented that several of its stock examples are not
passive constructions at all, merely limp ones. `writing-rules.md` §3.6–3.7 is
correct and precise: passive is banned in procedures, and permitted in
descriptive text when the agent is unknown or genuinely irrelevant. Use that
rule. Do not flag a sentence as passive because it is weak; check whether it
actually has a passive construction.

---

## The paragraph

STE caps paragraphs at six sentences and one topic. That is a ceiling, not a
method. Outside full STE, the paragraph is the unit you compose in.

### Begin with the sentence that states the point

Technical readers scan first and read second. A paragraph whose point arrives
last is a paragraph most readers never reach. Put the claim in the first
sentence, then support it.

> **Buried:** We looked at three queue implementations. Redis was already in the
> stack. RabbitMQ had the routing features but needed a new operational
> playbook. Kafka was more than we needed. We chose Redis.

> **Front-loaded:** We chose Redis for the queue, because it was already in the
> stack. RabbitMQ had better routing but would have needed a new operational
> playbook, and Kafka was more capacity than we needed.

The exception is genuine narrative — an incident write-up that walks the reader
through a discovery in the order it happened. There the sequence *is* the point.
Say so in the first sentence, then keep the order.

### One paragraph, one job

Break when the job changes: from claim to evidence, from problem to solution,
from one component to the next. A paragraph that changes job mid-way makes the
reader re-read it to find the seam.

### Let length follow the work

A one-sentence paragraph is legitimate and emphatic. Use it when a point must
stand alone. Do not use it three times in a row — the effect is gone after the
first.

---

## The sentence

### Express coordinate ideas in the same grammatical form

STE §4.3 applies parallelism to vertical list items. It matters just as much
inside a sentence, across headings, and in bullets.

| Not parallel | Parallel |
|---|---|
| The migration validates the schema, backs up the table, and then the data is copied. | The migration validates the schema, backs up the table, and copies the data. |
| The flag not only controls the retries but also it sets the timeout. | The flag not only controls the retries but also sets the timeout. |
| Faster builds, better caching, and we reduced flakiness. | Faster builds, better caching, and fewer flaky tests. |

Correlative pairs — `both … and`, `not only … but also`, `either … or` — are the
common failure. Whatever follows the first half must be the same part of speech
as what follows the second.

Parallelism is not decoration. Matching form signals matching status, so broken
parallelism tells the reader that one item differs when it does not.

### Keep related words together

Modifiers attach to whatever sits nearest. This is the most common source of
ambiguity in prose that has already passed a length check.

| Ambiguous | Fixed |
|---|---|
| The parser only returns an error when the file is empty. | The parser returns an error only when the file is empty. |
| The job that fails frequently locks the table. | The job that frequently fails locks the table. |
| We told the team on Monday the deploy had been reverted. | On Monday we told the team that the deploy had been reverted. |

`only` is the worst offender. It modifies whatever follows it, and writers put it
next to the verb by reflex. Put it next to the thing it limits.

The second example is a squinting modifier: `frequently` can attach backward to
`fails` or forward to `locks`, and the sentence gives no way to choose. Move it.

### Put the emphatic word at the end

STE §6.5 covers the paragraph-cohesion version of this — old information first,
new information last. The same mechanism works for emphasis. The end of a
sentence is the position a reader remembers.

> **Flat:** This design fails under sustained load, in our experience.
> **Emphatic:** In our experience, this design fails under sustained load.

Trailing qualifiers waste the strongest position in the sentence. Move them to
the front or cut them.

### Avoid a run of loose sentences

A loose sentence tacks clauses on with `and`, `but`, or `so`. One is fine. Three
in a row turns the prose into a list that has forgotten it is a list.

> **Loose:** We shipped the patch and the error rate dropped for an hour and
> then it climbed again and we rolled back.

> **Rebuilt:** We shipped the patch. The error rate dropped for an hour, then
> climbed again. We rolled back.

Note that each rebuilt sentence would pass a word-count check. The length rule
never catches this; only the ear does.

### Put statements in positive form

Say what is, not what is not. Negation makes the reader construct the positive
themselves, and doubled negation makes them do it twice.

| Negative | Positive |
|---|---|
| The endpoint did not accept the request. | The endpoint rejected the request. |
| Do not use a value that is not in the allowed list. | Use a value from the allowed list. |
| This is not an uncommon failure. | This failure is common. |
| The retry logic is not always reliable. | The retry logic fails under network partitions. |

The last pair is the useful one. `not always reliable` sounds like a hedge and is
actually a gap in the writer's knowledge. Forcing the positive form exposes it —
which is the same move `SKILL.md` prescribes for rewriting: flag what you cannot
resolve rather than papering over it.

---

## Restraint

These govern voice. They matter most in the middle register, where the writing
has room to go wrong in ways full STE structurally prevents.

**Do not overwrite.** Enthusiasm in the prose does not transfer to the reader. A
sentence carrying three adjectives usually has one real claim in it.

**Do not overstate.** One inflated claim makes a careful reader discount
everything around it. `This eliminates all latency` is not a stronger version of
`this cuts p99 latency from 800ms to 40ms` — it is a weaker one, because it
cannot be checked.

**Cut the qualifiers.** `very`, `rather`, `quite`, `fairly`, `somewhat`,
`pretty`, `really`. They dilute the word they attach to. If `slow` is not strong
enough, `very slow` will not fix it — give the number.

**Do not affect a breezy manner.** Forced informality reads as nervous. It ages
badly, translates poorly, and in technical writing it usually appears exactly
where the writer is least confident.

**Prefer the standard construction to the offbeat one.** Novel phrasing draws
attention to the writing at the moment the reader needs attention on the
subject.

**Revise.** First drafts encode the order you worked things out in, not the
order a reader needs. The rewrite procedure in `SKILL.md` — read for
propositions, rebuild — applies to your own prose too.

---

## Where this conflicts with STE

Four real conflicts. Register decides each one.

### 1. Varied wording vs. one name per thing

**STE §1.11 wins in every register, without exception.** Never call one thing
two names. If it is the auth token in paragraph one, it is not the bearer
credential in paragraph four — a reader who sees two names looks for two things.

Variation is fine everywhere else: connectives, verbs of description, sentence
openings. The rule binds *named entities*, not vocabulary in general. This is
the conflict writers get wrong most often, because avoiding repetition is a
habit trained early and applied indiscriminately.

### 2. "Omit needless words" vs. "do not drop words"

These look opposed and are not. They target different things:

- **Omit needless words** cuts empty phrases: `in order to`, `due to the fact
  that`, `it is important to note that`.
- **STE §4.2** protects function words: `the`, `a`, `that`, and relative
  pronouns.

Cutting `in order to` to `to` is compression. Cutting `the value that the
function returns` to `value returned by function` is damage. Compress phrases;
keep the grammar.

### 3. Sentence length

The 20/25-word caps are **hard limits in full STE and guidance elsewhere.** In
the middle register, a well-built 35-word sentence with clear structure beats
three choppy ones. What does not change is the underlying test: one idea per
sentence, and the reader should never have to hold state across a clause
boundary to parse it.

### 4. Figurative language

STE bans metaphor, idiom, and humor outright, because they do not survive
translation and a reader who misses one cannot tell they missed it. That ban
holds in full STE. In the middle register, a plain analogy that explains a
mechanism is allowed and often the shortest path. In spirit-only, the ban lifts.

Idiom stays risky at every register when the audience is international. An
analogy explains; an idiom just encodes.

---

## Not actually rules

The style tradition carries prohibitions that were never grammar. Applying them
produces worse sentences than the ones they correct, and the pull to apply them
is strong, so they are listed explicitly.

| Non-rule | Reality |
|---|---|
| Never split an infinitive | `to quickly restart the worker` is correct English and often clearer, because the alternative placements change what the adverb modifies |
| Never end a sentence with a preposition | `the config file the parser reads from` is fine; the alternative is usually stilted |
| Never begin a sentence with `and` or `but` | Both are ordinary sentence openers and lighter than the formal connectives |
| Never use `they` for one person | Singular `they` is standard, and the STE general recommendations already ask for inclusive language |
| Never start a sentence with `however` | Not a grammar rule. STE avoids `however` for a different and legitimate reason — `but` is the approved word (see `dictionary.md`) — so prefer `but` on vocabulary grounds, not position |
| Never use the passive | See the correction at the top of this file |
| Never use a contraction | Register-dependent. Wrong for a runbook, fine for a README or an email |

The `however` row is the distinction worth holding on to. STE's objection is
about word choice; the folk rule is about sentence position. One is worth
obeying and the other is not.

---

## Self-check

Add these to the `SKILL.md` self-check when the register is 2 or 3. They catch
what the length and vocabulary checks miss.

- A paragraph whose point is not in its first sentence, outside deliberate
  narrative
- Coordinate ideas in mismatched grammatical form, especially after `not only`
  or `both`
- `only` sitting next to the verb instead of the thing it limits
- A modifier that can attach in two directions
- Three or more consecutive loose sentences
- A claim stated in the negative that would be shorter and clearer positive
- `very`, `quite`, `rather`, `fairly`, `somewhat`
- An unfalsifiable superlative where a number would fit
- One thing called by two names

---

## A note on the source

William Strunk Jr. published *The Elements of Style* in 1918, and that edition is
in the public domain. The expanded editions that E. B. White revised from 1959
onward, including his chapter on style, remain under copyright. This file states
its principles in its own words with its own examples, and reproduces neither
edition's text.

It is also not a faithful summary, by design. The book mixes durable composition
advice with prohibitions that later linguistic work showed to be folklore, and
its treatment of the passive voice is the well-known example — the flaw is in
the identification, not just the emphasis. The principles kept here are the ones
that hold up; the ones that do not are in "Not actually rules" above, marked as
such.
