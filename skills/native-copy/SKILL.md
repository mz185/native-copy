---
name: native-copy
description: When producing copy in more than one language, default to native-feeling copy instead of literal translation. The unprompted default when localizing is word-for-word conversion that reads as translationese; this skill flips that default so Claude writes each locale as a native copywriter for that market would, WITHOUT the user having to ask for "native feel" every time. Use it whenever the project has more than one locale and Claude is generating or editing user-facing copy alongside code, in localization files (ARB, JSON, YAML, .po, .strings, CSV), hardcoded UI strings, marketing pages, onboarding, errors, button labels, emails, or app-store listings. Trigger on requests like "add a French locale", "localize this app", "translate these strings", or any time copy is produced in more than one language, especially when the user says "translate", because the goal is native copy, not literal translation. Treat the source-language string as a brief describing the UI moment, not text to convert word-for-word.
---

# Native Copy

## What this skill is for

The unprompted default, when asked to localize or translate, is **literal translation**: converting the source string word-for-word into the target language. The result is usually grammatically correct and usually *translationese*. It carries the source language's sentence rhythm, idioms, formality level, and word order into the target, and native speakers feel the seams immediately. A button three words too long. A greeting no one would actually say. A politeness register that's slightly off.

The point of this skill is to **change that default**. Without it, getting native-feeling copy requires the user to explicitly ask for "native feel, not a literal translation" on every single request. With it, native-first becomes the automatic behavior for multi-locale copy, and the user shouldn't have to keep asking.

The move that makes this work is simple to state and easy to forget under time pressure:

> **The source string is a brief, not a source. Read it for *what the user needs to understand or do at this moment*, then write each locale the way a native copywriter for that market would write it from scratch given the same brief.**

A literal translation answers "what do these words mean in language X?" Native copy answers "what would a person in market X expect to read here?" Those produce different text, and the second one is the goal, by default, without being asked.

## When to apply it

Apply automatically, without waiting to be asked, whenever **both** of these are true:
1. Copy that an end user will read is being produced or edited (UI strings, marketing, onboarding, errors, emails, store listings, notifications), and
2. More than one locale is involved, OR the project's i18n setup shows it supports multiple locales (multiple ARB/JSON locale files, an `intl` / `i18n` config, a `locales/` directory, etc.)

It applies regardless of stack or file format: Flutter ARB, web JSON/YAML, gettext `.po`, Apple `.strings`, Android `strings.xml`, CSV exports, or strings hardcoded directly in components. The mechanics of *where the text lives* differ; the copywriting principle does not.

It does **not** apply to single-language projects, to code identifiers/comments, or to content where literal fidelity is the explicit requirement (legal text a lawyer signed off on, regulated medical wording, exact quoted material). When fidelity is required, say so and translate faithfully instead, flagging the switch so the user knows.

## The workflow

### 1. Establish the brief for each string

For every string you're localizing, infer from the source value and its key/context:
- **Intent**: what is the user doing here? (confirming a destructive action, recovering from an error, being nudged to convert, being reassured after a payment)
- **Register**: formal, neutral, or casual? Transactional or warm? Match the product. A banking app and a food-delivery app give the same brief different voices.
- **Surface and constraint**: is this a button (tight), a toast (short), a headline (punchy), or body copy (room to breathe)? UI surface caps length and shapes phrasing.
- **Audience**: who reads this in the target market, and how do they actually talk about this thing?

The key name is a strong signal: `delete_confirm_button`, `payment_success_subtitle`, `onboarding_step2_cta` each tell you intent, surface, and tone before you read the value.

### 2. Write each locale natively from the brief

For each target locale, write what a native copywriter would produce, not a conversion of the source. This means you are free to, and often should:
- restructure the sentence (verb-first, different clause order) to match how the language flows;
- swap idioms for the target market's equivalent rather than calquing the source idiom;
- adjust **politeness/formality register** to the target's norms (e.g. T–V distinction: French *tu/vous*, German *du/Sie*, Spanish *tú/usted*; Japanese keigo levels), picking the level that matches the product's relationship with its user and staying consistent;
- change length, since a punchy three-word English CTA may want a different number of words to land naturally;
- localize, not just translate, culturally bound references (date/number/currency formats, examples, names, metaphors, units).

The English (or source) text's job is done once you've extracted the brief. Don't let its wording leak into the target unless it genuinely is the most natural phrasing.

### 3. Respect the mechanical guardrails, always

Native rewriting freedom stops exactly where it would break the software. These are non-negotiable regardless of how freely you rewrite:
- **Preserve every placeholder / interpolation token exactly** (`{name}`, `%s`, `%1$s`, `{{count}}`, `:param`). You may move a token to wherever grammar puts it in the target, but never rename, drop, add, or alter one.
- **Keep ICU MessageFormat structure valid**: `plural`, `select`, `selectordinal` blocks and their categories. Different languages need different plural categories (e.g. Polish has `one/few/many/other`; Arabic has six). Add the categories the target language actually requires rather than copying the source's set blindly. See `references/icu-and-formats.md`.
- **Never silently drop, rename, or reorder existing keys.** Match the existing file's key set. If a key seems obsolete, flag it rather than deleting it.
- **Leave brand names, product names, and trademarked terms unchanged** unless the user explicitly says they have localized brand variants.
- **Match the file's existing format and conventions** exactly: quoting style, escaping, metadata blocks (e.g. ARB's `@key` description entries), key ordering, indentation. Read an existing locale file first and mirror it. See `references/icu-and-formats.md` for per-format specifics.
- **Flag length risk.** When a native rewrite is likely to overflow a known tight surface (a button, a tab label, a fixed-width badge), note it so the user can check the UI rather than discovering clipping later.

### 4. Maintain consistency across the file (the glossary/voice layer)

A 200-string file localized string-by-string drifts: the same feature gets named three ways, formality wobbles, the product's voice is inconsistent. Prevent this:
- **Establish a voice and glossary once per project, not per string.** Before localizing a batch, settle the formality/register level per locale, how key product nouns and feature names render in each locale, and any terms that must stay in the source language. If the user hasn't provided this and the batch is large, ask for it once up front, or propose a draft glossary from the existing strings and confirm.
- **Reuse those decisions** across the whole batch so terminology and tone stay uniform.
- If a project glossary file exists (e.g. a `GLOSSARY.md`, a terminology sheet), read and follow it.

### 5. Edit the actual files; log the reasoning

- **Write the localized strings into the real locale files in place** in the project's format. Don't just print translations into the chat for the user to copy around. (If the user explicitly only wants to see proposals first, do that instead.)
- **Keep a brief rationale log** for strings where the native version diverges meaningfully from a literal reading of the source: one short line per such string (e.g. *"`empty_cart_cta`: EN 'Start shopping' to ES 'Descubre productos', because Spanish e-commerce CTAs lead with discovery, not the imperative 'start'"*). This is cheap insurance: it lets the user (or a native reviewer) spot-check intent without re-reading every string. Don't log strings that are straightforward.

### 6. Be honest about your ceiling

Native-feeling copy in a language you handle well is achievable; perfection is not, and it degrades for lower-resource languages and culturally loaded marketing. For consumer-facing campaigns and any high-stakes surface, recommend a quick native-speaker review, framing your output as a strong draft that's structurally and idiomatically native, not as a final sign-off. Where a phrase is genuinely ambiguous or you're unsure of the target idiom, flag it rather than guessing confidently.

## A worked contrast

Source key `checkout_almost_there_subtitle`, English value: `You're almost there! Just one more step.`

**Translationese (avoid).** French: *"Vous y êtes presque ! Juste une étape de plus."* Grammatical, but a calque of the English cheerleading structure.

**Native (aim for).** French: *"Plus qu'une étape avant de finaliser votre commande."* It leads with the concrete remaining action the way French checkout copy tends to, drops the English-style exclamatory "almost there!", and reads like it was written in French. Register stays *vous* (transactional commerce default). Rationale logged because it diverges from the literal source.

## Reference files

- `references/icu-and-formats.md`: placeholder syntax, ICU plural/gender rules per language family, and per-format conventions (ARB, JSON/i18next, gettext .po, Apple .strings, Android strings.xml, CSV). Read it when you're about to edit a specific format or handle plurals/gender.
