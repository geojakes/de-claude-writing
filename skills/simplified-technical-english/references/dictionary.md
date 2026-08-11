# Controlled vocabulary

The official ASD-STE100 dictionary holds roughly 900 approved words. This file
does not reproduce it. It gives the conventions, the substitutions that come up
constantly, and — more useful in practice — the words whose *meaning* is
restricted rather than banned. Those are the ones that slip through, because
they look approved.

For certification work, use the official dictionary from asd-ste100.org.

## Contents

- [How the dictionary works](#how-the-dictionary-works)
- [Restricted meanings](#restricted-meanings-the-dangerous-ones)
- [Modal verbs](#modal-verbs)
- [Substitution table](#substitution-table)
- [Phrases to dissolve](#phrases-to-dissolve)
- [Building a project word list](#building-a-project-word-list)

---

## How the dictionary works

Each entry fixes three things:

1. **The word.** Approved words are printed in uppercase in the standard;
   unapproved words in lowercase.
2. **The part of speech.** Usually one. `test` is a noun only. `oil` is a noun
   only.
3. **The approved meaning.** Usually one, stated as a definition, with an STE
   example and a non-STE example side by side.

Unapproved entries are still listed, each pointing at what to use instead. That
is the part worth internalizing: the standard does not just ban `utilize`, it
tells you to write `use`.

Two escape hatches, and only two: **technical names** (nouns) and **technical
verbs** from an approved category. Everything else must come from the
dictionary.

---

## Restricted meanings — the dangerous ones

These words are approved. Using them with the wrong meaning is still a
violation, and it is the violation most likely to survive review, because the
sentence looks clean.

| Word | Approved meaning only | Do not use it to mean | Use instead |
|---|---|---|---|
| `follow` | come after in sequence | obey, comply with | `obey`, `do as`, `use` |
| `since` | from a past time until now | because | `because` |
| `as` | in comparison with | because; at the same time as | `because`, `while` |
| `while` | during the time that | although, whereas | `but`, `although` is not approved — recast |
| `once` | one time | when, after | `after`, `when` |
| `about` | on the subject of; approximately | around (position), moving | `around`, `near` |
| `just` | exactly | only; a moment ago | `only`, `recently` |
| `like` | similar to | such as; enjoy | `such as` |
| `only` | no more than | recast if it modifies a verb | place next to what it limits |
| `may` | *(not approved as possibility)* | might, possibly | `can`, `it is possible that` |
| `should` | *(not approved)* | ought to, recommended | `must`, or `we recommend that you` |
| `well` | *(adverb; restricted)* | thoroughly | `completely`, `fully` |
| `right` | correct | the direction, unless the entry allows it | `right-hand` for direction |
| `set` | fix a value | a group; a collection | `group`, `assembly` |
| `run` | *(restricted)* | operate, function, execute (except computing) | `operate`, or the computing verb |
| `check` | *(restricted)* | inspect, test, verify, confirm | `examine`, `do a test of`, `make sure that` |

`check` deserves its own note. In everyday writing it collapses four distinct
actions: look at it, measure it, confirm a fact, and tick a box. In a procedure
those are four different jobs with four different outcomes. Split them.

---

## Modal verbs

STE narrows the modals hard, because they encode obligation and English speakers
disagree about their strength.

| Meaning | Write |
|---|---|
| Obligation | `must` |
| Prohibition | `do not` |
| Capability | `can` |
| Incapability | `cannot` |
| Possibility | `it is possible that`, or state the condition |
| Permission | `you can`, or `it is permitted to` |
| Recommendation | `we recommend that you` (and say who "we" is) |

Banned as modals: `should`, `may`, `might`, `could`, `would`, `shall`, `ought`.

`shall` is the sharpest conflict with existing practice. Legal, contractual, and
RFC-style documents use `shall` and `should` as terms of art. See
`software-english.md` for how to handle RFC 2119 keyword documents without
breaking either convention.

---

## Substitution table

Not approved → approved. Organized by what they do to a sentence.

### Verbs that hide a simpler verb

| Not approved | Use |
|---|---|
| accomplish, execute, perform, conduct, carry out | `do` |
| utilize, employ | `use` |
| obtain, acquire, procure, secure | `get` |
| provide, furnish, supply *(as verb)* | `give`, `send` |
| ensure, verify, ascertain, confirm | `make sure that`, `examine`, `do a test of` |
| indicate, denote, signify | `show` |
| initiate, commence | `start` |
| terminate, cease, discontinue | `stop`, `end` |
| modify, alter, amend | `change` |
| eliminate, extract, withdraw | `remove` |
| fabricate, manufacture, construct | `make`, `build` |
| require, necessitate | `need` |
| retain, maintain *(possession)* | `keep` |
| transmit | `send` |
| depress *(a button)* | `push` |
| illuminate | `light`, `come on` |
| facilitate | `help`, `make easy` |
| implement | `do`, `install`, `add` |
| assist | `help` |
| attempt, endeavor | `try` |
| demonstrate | `show` |
| determine | `find`, `calculate`, `decide` |
| possess | `have` |
| comprise, constitute | `have`, `include` |
| reside, be located | `is`, `is in` |
| permit | `let`, `allow` |
| prohibit | `do not`, `prevent` |
| advise, notify | `tell` |
| request | `ask` |
| purchase | `buy` |
| render | `make` |
| monitor | `watch`, `examine` |
| locate | `find`, `put` |

### Adjectives and adverbs

| Not approved | Use |
|---|---|
| numerous, multiple | `many` |
| sufficient / insufficient | `enough` / `not enough` |
| excessive | `too much` |
| optimum, optimal | `best` |
| equivalent | `equal`, `the same as` |
| adjacent | `near`, `next to` |
| initial | `first` |
| subsequent | `next`, `later` |
| previously | `before` |
| approximately | `about` |
| additional, supplementary | `more`, `other` |
| identical | `the same` |
| appropriate, proper | *say what it must satisfy* |
| significant, substantial | *give the number* |
| various | `different`, `some` |
| feasible, viable | `possible` |

`appropriate`, `proper`, `correct`, and `significant` are worth a second look.
They promise a criterion and never deliver it. "Set the timeout to an
appropriate value" tells the reader nothing they did not already know. If you
cannot supply the criterion when rewriting someone else's draft, flag it — do
not smooth it over.

### Nouns

| Not approved | Use |
|---|---|
| component, element | `part` |
| portion, segment | `part`, `section` |
| majority | `most` |
| magnitude | `size` |
| vicinity | `area near` |
| commencement | `start` |
| termination | `end` |
| utilization | `use` |
| assistance | `help` |
| requirement | `what you need` |
| capability | `what it can do` |
| functionality | *name the function* |
| methodology | `method` |
| individual | `person` |

---

## Phrases to dissolve

Multi-word constructions that always compress.

| Not approved | Use |
|---|---|
| in order to | `to` |
| for the purpose of | `to` |
| prior to | `before` |
| subsequent to, following | `after` |
| in the event that | `if` |
| in the case of | `if`, `for` |
| with regard to, regarding, in relation to | `about` |
| in accordance with | `as`, `obey`, `use` |
| in conjunction with | `with` |
| in excess of | `more than` |
| a number of | `some`, `many`, *or the number* |
| at this point in time | `now` |
| due to the fact that | `because` |
| in the vicinity of | `near` |
| by means of, via | `by`, `with`, `through` |
| is capable of | `can` |
| is able to | `can` |
| it is necessary to | `you must` |
| there is / there are | *recast with a real subject* |
| however | `but` |
| therefore, thus, hence | `therefore` *(one of them, consistently)* |
| moreover, furthermore, additionally | `also` |
| and/or | *state which* |
| etc. | *complete the list, or write* `and other …` |

`there is` / `there are` deserves attention in rewriting work. It buries the
subject and usually signals a sentence that can be halved:
`There are three parameters that control the retry behavior.` →
`Three parameters control the retry behavior.`

---

## Building a project word list

Rules 1.8 to 1.11 assume the writer works from an agreed set of technical names.
When you are writing for a project that has no list, build one as you go:

1. **Collect the nouns the document must name.** Every part, service, file,
   role, state, and error.
2. **Choose one name for each.** Short, already in use, unambiguous.
3. **Record the rejected alternatives** next to the chosen name. This is the
   part people skip and the part that keeps the list enforced — a reviewer
   needs to see that `bearer credential` was rejected in favor of `auth token`,
   not wonder whether the two are different.
4. **Reuse it without variation.** Including in headings, table columns, error
   strings, and diagrams.

If the user is writing more than one document in the same domain, offer to
produce this list as a deliverable. It outlives any single rewrite and it is
what makes the next rewrite fast.
