# STE for software and engineering documentation

ASD-STE100 was written for aircraft maintenance manuals, and a naive reading
suggests it cannot describe software at all — half the working vocabulary of
software is verbs the dictionary never approved.

It can, and the mechanism is in the standard itself. Rule 1.12 permits verbs
outside the dictionary when they belong to an approved **technical verb
category**, and the standard names *computer processes and applications* as one
of those categories, covering input and output processes and user-interface and
application processes. That is the hook. Everything below builds on it.

## Contents

- [Software technical verbs](#software-technical-verbs)
- [Software technical names](#software-technical-names)
- [Software-specific traps](#software-specific-traps)
- [RFC 2119 and normative keywords](#rfc-2119-and-normative-keywords)
- [Patterns by document type](#patterns-by-document-type)

---

## Software technical verbs

Permitted as technical verbs when they describe an actual computer process.
They are not licensed as general English — `deploy the team` is not covered by
`deploy the service`.

**Input, output, and interaction**
click, tap, swipe, drag, drop, scroll, type, enter, press, select, open, close,
save, print, copy, paste, upload, download, log in, log out, sign in, sign out

**Execution and lifecycle**
run, execute, start, stop, restart, reboot, launch, terminate, install,
uninstall, upgrade, downgrade, deploy, roll back, roll out, build, compile,
link, package, publish, release

**Data operations**
read, write, create, update, delete, insert, append, query, filter, sort,
index, parse, serialize, deserialize, encode, decode, encrypt, decrypt, hash,
compress, validate, migrate, back up, restore, sync, replicate

**Network and services**
connect, disconnect, send, receive, request, respond, retry, time out, cache,
throttle, route, proxy, subscribe, publish, poll, stream, authenticate,
authorize

**Version control**
commit, push, pull, fetch, merge, rebase, clone, branch, tag, revert,
cherry-pick, stash

**Memory and resources**
allocate, free, mount, unmount, lock, unlock, spawn, fork, join, block, flush

Two constraints still apply. **Use the simple tenses only** — `the service
listens on port 8080`, never `is listening`. And **do not turn these verbs into
nouns** (Rule 1.13): write `Rebuild the index`, not `Do a rebuild of the index`.
The reverse also holds — do not verb the nouns below.

---

## Software technical names

Nouns are the easy case: Rule 1.5 already permits technical names freely, so
domain nouns need no special licence. What matters is Rules 1.9 to 1.11 —
pick the short familiar name, and use exactly one name per thing.

**Interfaces and protocols**
API, endpoint, request, response, header, body, payload, status code, method,
route, webhook, socket, port, protocol, certificate, token, key, credential,
scope, session, cookie

**Data**
schema, table, row, column, field, record, index, key, query, transaction,
migration, snapshot, checksum, encoding, format, file, directory, path,
buffer, stream, queue, topic, partition, offset

**Code**
repository, branch, commit, tag, pull request, module, package, dependency,
function, method, class, interface, type, variable, constant, parameter,
argument, return value, exception, stack trace, test, fixture, mock

**Runtime**
process, thread, container, image, pod, node, cluster, instance, replica,
service, daemon, worker, job, task, scheduler, cron job, environment variable,
configuration file, feature flag

**Observability**
log, log entry, trace, span, metric, counter, gauge, histogram, alert,
dashboard, latency, throughput, error rate, timeout, retry, backoff, quota,
rate limit

### Naming discipline

Software documentation breaks Rule 1.11 more than any other genre, because the
same thing genuinely has several real names — the thing is `user_id` in the
schema, `userId` in the API, `the user identifier` in prose, and `the ID` in
conversation.

Choose one prose name and hold it. Give the code identifier once, in code font,
next to the prose name on first use, then use the prose name:

> The request must include the user identifier (`user_id`). If the user
> identifier is absent, the endpoint returns status code 400.

---

## Software-specific traps

Words that pass a spell-check, pass a style guide, and still leave the reader
guessing.

| Word | The problem | Do instead |
|---|---|---|
| `support` | Does it work, is it tested, is it maintained, or will someone answer a ticket? | State the behavior: `The client accepts TLS 1.3.` |
| `handle` | Catch, log, retry, ignore, or recover? | Name the action: `The worker retries the request three times.` |
| `manage` | Almost always empty | Name what it does |
| `process` | Empty as a verb | Name the transformation |
| `leverage`, `enable` | Marketing verbs | `use`; `let you` |
| `simply`, `just`, `easily` | Tells the reader their difficulty is their fault | Delete |
| `should` (behavior) | Prediction or requirement? | `The endpoint returns 200.` or `The endpoint must return 200.` |
| `may` (behavior) | Permission or possibility? | `can`, or state the condition |
| `invalid` | Malformed, unauthorized, expired, or out of range? | Say which |
| `fail`, `error` (bare) | No actionable content | Give the condition and the result |
| `configure`, `set up` (bare) | Names no action | Give the file, the key, and the value |
| `robust`, `scalable`, `performant` | Unfalsifiable | Give the number and the condition |
| `and/or` | Banned outright | State which |
| `etc.` | Reader cannot complete the list | Complete it |
| `above`, `below` | Breaks in reflowed and translated layouts | Cross-reference by name |

`support` and `handle` are worth dwelling on. They are the two verbs that most
often carry a decision the writer has not made. When a rewrite hits one, that is
usually a signal to ask the user what the actual behavior is, rather than to
find a synonym.

---

## RFC 2119 and normative keywords

STE bans `should`, `may`, and `shall` as modals. RFC 2119 makes MUST, SHOULD,
MAY, and SHALL load-bearing terms of art in specifications, protocol documents,
and standards contributions. This is a real conflict, not a misunderstanding.

**Resolution:** normative keywords win inside a document that declares RFC 2119
conformance. That declaration turns them into defined technical terms, which is
exactly the escape the standard already provides for domain vocabulary.

Apply it precisely:

- Write the keywords in **uppercase**, so they read as defined terms and not as
  ordinary modals.
- Use the keyword only in normative statements. In explanatory prose in the same
  document, revert to STE: `can`, `must`, `we recommend that you`.
- Apply every other STE rule normally — sentence length, active voice, one idea
  per sentence, approved vocabulary.
- Note the exception once, near the conformance declaration, so a reviewer
  auditing the document against STE knows it was a decision.

> The client MUST send the `Authorization` header. If the header is absent, the
> server returns status code 401. We recommend that you cache the token until
> it expires.

The same pattern covers contractual and regulatory documents that define
`shall`. Outside such a document, there is no exception — `should` in a README
is just an unclear `must`.

---

## Patterns by document type

### Error messages

Three parts, in this order: what happened, why, what to do. Under 20 words for
the first two. No blame, no apology, no exclamation.

| Not STE | STE |
|---|---|
| Oops! Something went wrong. | Cannot save the file. The disk is full. Delete some files, then try again. |
| Invalid input | The date is not valid. Use the format YYYY-MM-DD. |
| Authentication failed | The token expired. Log in again to get a new token. |

Name the object precisely. `The file` is better than `it`; `config.yaml` is
better than `the file`.

### API reference

Each parameter description is a descriptive sentence: type, meaning,
constraint, default. One sentence each. Present tense. No `should`.

> `timeout` (integer). The maximum time in seconds to wait for a response. The
> value must be from 1 to 300. The default value is 30.

Describe what the endpoint *does*, not what the caller *wants*:
`Returns the user record.` not `Lets you retrieve user information.`

### Release notes

One change per bullet. Start with the verb in simple past for what changed, or
simple present for what it now does. Name the affected component first when the
list is long enough to scan.

> - Added support for TLS 1.3. → **Added:** The client now accepts TLS 1.3.
> - Fixed a bug where the parser would sometimes fail on nested arrays. →
>   **Fixed:** The parser failed on arrays with more than three levels. The
>   parser now reads arrays with any number of levels.

### Runbooks and incident procedures

Full STE, no compromise. This is the genre STE was built for — a person acting
under time pressure with imperfect English and imperfect sleep.

Every step imperative. Condition before action. Expected result after each step
so the reader can confirm before continuing. Warnings before the step.

> **CAUTION:** Do not restart the primary node before you promote a replica. If
> you restart the primary node first, writes are lost.
>
> 1. Find the replica with the lowest lag. Run `SELECT * FROM replicas;`
>    The lag column shows the delay in seconds.
> 2. Promote that replica. Run `pg_ctl promote -D /var/lib/pg`.
>    The command prints `server promoting`.
> 3. If the command fails, go to step 6.

### README and getting-started guides

Middle register. Keep the STE discipline for anything the reader executes —
every command, every prerequisite, every step is full STE. Let the surrounding
explanation breathe.

State prerequisites as conditions the reader can check, not as assumptions.

### Commit messages and pull request descriptions

Imperative, present tense, one change per message. This convention already
matches STE Rule 5.1.

> `Add retry logic to the upload handler` — not `Added retry logic` or
> `This commit adds retry logic`.

In the body, one idea per sentence. State what changed and why. Do not describe
the diff; the diff is available.

### UI microcopy

Full STE, plus a length constraint tighter than the standard's. Buttons take a
verb: `Save`, `Delete file`, `Send invitation`. Never `OK` where a verb fits —
`OK` makes the reader re-read the dialog to work out what they are agreeing to.

Confirmation dialogs state the consequence and its scope:

> Delete 12 files? You cannot undo this. → **Delete 12 files** / **Cancel**

### Code comments and docstrings

Simple present, describing what the code does now. Not what you intended, not
what it used to do.

> `# Returns None if the cache is empty.` not
> `# This should return None if there's nothing in the cache.`
