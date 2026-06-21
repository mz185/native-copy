# native-copy

![version](https://img.shields.io/badge/version-1.0.0-blue) ![formats](https://img.shields.io/badge/formats-ARB%20%7C%20JSON%20%7C%20.po%20%7C%20.strings%20%7C%20XML-green) ![license](https://img.shields.io/badge/license-MIT-green)

A Claude Code skill that **flips the default when localizing: from literal translation to native-feeling copy.**

## Why it exists

Ask Claude Code to localize or translate strings and the default behavior is *literal translation*: each string converted word-for-word into the target language. The output is grammatically correct and unmistakably *translationese*, carrying the source language's rhythm, idioms, formality, and word order into the target. Native speakers spot it instantly.

The practical consequence: to get copy that actually reads native, you have to add "make it sound native, not a direct translation" to **every single request.** Every locale, every batch, every time.

This skill removes that step. It makes native-first the **automatic default** for multi-locale copy, so you stop having to ask, and it keeps that choice consistent across every locale and every batch instead of depending on whether you remembered to spell it out.

## The core idea

> **The source string is a brief, not a source.** Read it for *what the user needs to understand or do at this moment*, then write each locale the way a native copywriter for that market would write it from scratch given the same brief.

A literal translation answers *"what do these words mean in language X?"*
Native copy answers *"what would a person in market X expect to read here?"*

These produce different text. The second one is the goal, by default, without being asked.

## What it does

When Claude is generating or editing user-facing copy in a multi-locale project, the skill:

- Treats each source string as a **brief** (intent, register, UI surface, audience) rather than text to convert word-for-word.
- Writes each locale **natively**: free to restructure sentences, swap idioms for local equivalents, adjust politeness/formality register (e.g. T–V distinction, keigo), and change length to read naturally.
- Respects **mechanical guardrails** so it never breaks the code: preserves interpolation placeholders exactly, keeps ICU `plural`/`select` structures valid (with the correct plural categories per target language), never drops or renames keys, leaves brand/product names untouched, and matches the file's existing format and conventions.
- Maintains a **per-project voice and glossary** so terminology and tone stay consistent across a whole file rather than drifting string by string.
- **Edits the actual locale files in place** and logs a short rationale for strings that diverge meaningfully from the literal source, plus flags length risks on tight UI surfaces.
- Knows its **limits**: for high-stakes consumer campaigns it recommends a native-speaker review, and for content where literal fidelity is required (legal/regulated text, exact quotes) it switches to faithful translation and says so.

## Supported formats

Format-agnostic. The copywriting principle is the same everywhere; the skill handles the per-format mechanics for:

- Flutter ARB (`intl_*.arb`, `app_*.arb`)
- Web JSON (i18next and generic)
- YAML
- gettext `.po`
- Apple `.strings` / `.stringsdict`
- Android `strings.xml`
- CSV exports (TMS round-trips)
- Strings hardcoded directly in components

## A worked contrast

Source string `You're almost there! Just one more step.` (a checkout subtitle).

**Literal default (what you get without this skill).** French: *"Vous y êtes presque ! Juste une étape de plus."* Grammatical, but a calque of the English cheerleading structure.

**Native (what this skill defaults to).** French: *"Plus qu'une étape avant de finaliser votre commande."* Leads with the concrete remaining action the way French checkout copy does, drops the English-style exclamation, reads like it was written in French.

## Installation

### Option A: install as a Claude Code plugin
```
/plugin marketplace add mz185/native-copy
```
```
/plugin install native-copy@native-copy
```

Then run `/reload-plugins` (or restart) so the skill is available in the session. As a plugin the skill is namespaced, so you can invoke it explicitly as `/native-copy:native-copy`, or let Claude load it automatically when the task fits.

### Option B: drop the folder in your skills directory
Copy `skills/native-copy/` into `~/.claude/skills/` (personal, all projects) or `.claude/skills/` (project-scoped). The result must be `~/.claude/skills/native-copy/SKILL.md`, not nested deeper. Restart Claude Code so the new skill directory is watched.

## Repository contents

```
native-copy/
├── .claude-plugin/
│   ├── marketplace.json          # catalog Claude Code reads on `/plugin marketplace add`
│   └── plugin.json               # plugin manifest
├── skills/
│   └── native-copy/
│       ├── SKILL.md              # the skill: the default-flip + the brief-not-source workflow
│       └── references/
│           └── icu-and-formats.md  # placeholder/ICU/plural rules and per-format conventions
```

## How it triggers

The skill activates automatically whenever Claude is producing or editing end-user-facing copy **and** more than one locale is involved (or the project's i18n setup shows multi-locale support). Phrases like *"add a French locale"*, *"localize this app"*, *"translate these strings"*, or *"we're going multi-language"* all trigger it, including when you say "translate", because the goal is native-feeling copy rather than literal translation.

## Status

Tested on three cases (French ARB with plurals, Spanish marketing JSON, German consent/legal), including the fidelity-boundary case where the skill correctly switches to faithful translation. For languages you can't personally vet, treat the output as a strong native-first draft and get a native-speaker review for high-stakes consumer surfaces.

## License

MIT, see [LICENSE](LICENSE).
