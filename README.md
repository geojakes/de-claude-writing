# de-claude-writing

A Claude Code plugin that writes and rewrites text in [ASD-STE100 Simplified
Technical English](https://asd-ste100.org).

STE is a controlled English standard from the aerospace and defence industry.
It does two things: it fixes one meaning to each approved word, and it applies a
writing ruleset of short sentences, active voice, and one idea per sentence.
The result removes choice from the reader. A tired reader, a non-native reader,
or a model that consumes your docs cannot guess wrong if there is nothing to
guess.

## Install

Add this repository as a plugin marketplace, then install the plugin:

```
/plugin marketplace add geojakes/de-claude-writing
/plugin install de-claude-writing@de-claude-writing
```

## What it does

The plugin supplies one skill, `simplified-technical-english`. Claude loads the
skill when you ask it to write, draft, edit, rewrite, simplify, tighten, or
proofread prose. You do not need to name the standard. "Clean this up" is
enough.

The skill first reads the register of the text, then chooses how much of the
standard to apply:

| Register | Applies to |
| --- | --- |
| Full STE | Procedures, runbooks, safety text, checklists, error messages, UI copy, API reference |
| STE discipline, natural surface | READMEs, design docs, release notes, incident write-ups, support replies, email |
| Spirit only | Persuasive writing, narrative, marketing, personal and creative work |

A wedding toast in full STE reads like a maintenance manual. The calibration
step prevents that.

## Contents

```
.claude-plugin/
  plugin.json                 Plugin manifest
  marketplace.json            Marketplace entry, so the repo installs directly
skills/
  simplified-technical-english/
    SKILL.md                  Core discipline and the rewrite procedure
    references/
      writing-rules.md        The full ruleset, in the standard's nine sections
      dictionary.md           Approved-word conventions and the substitution table
      software-english.md     STE for software: error messages, API reference, runbooks
```

Claude reads `SKILL.md` first and loads a reference file only when the work
needs it.

## On the source

The AeroSpace and Defence Industries Association of Europe publishes ASD-STE100
and supplies it free from asd-ste100.org. This plugin states the rules in its
own words and supplies its own working vocabulary. It does not reproduce the
text of the standard or its approved dictionary. For audit or certification
work, cite the official specification.

## License

MIT. See [LICENSE](LICENSE).
