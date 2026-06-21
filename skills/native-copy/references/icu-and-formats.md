# ICU, Placeholders, and Per-Format Conventions

Read this when you are about to edit a specific localization file format, or when a string involves plurals, gender, or interpolation. The goal: rewrite copy natively (per SKILL.md) **without** breaking the machinery the code depends on.

## Table of contents
1. Placeholders / interpolation tokens
2. ICU MessageFormat (plural, select, selectordinal)
3. Plural categories by language
4. Per-format conventions (ARB, i18next JSON, gettext .po, Apple .strings, Android strings.xml, CSV)

---

## 1. Placeholders / interpolation tokens

Tokens are contracts with the code. Preserve them **exactly**: same name, same syntax. You may reposition a token to wherever the target grammar naturally places it; you may not rename, add, remove, or reformat one.

Common syntaxes you'll encounter:
- ICU / ARB / i18next: `{name}`, `{count}`
- printf-style (gettext, .strings, Android): `%s`, `%d`, `%1$s`, `%2$d`. **Positional indices matter**: `%1$s`/`%2$s` let you reorder arguments grammatically while keeping them bound to the right value. Prefer positional forms when reordering.
- Android also: `\n`, `\'`, `\"` escaping; `%` must be `%%` when literal.
- Vue-i18n / others: `{0}`, `{1}`, named `{msg}`.

If reordering arguments is grammatically necessary and the format uses bare `%s`/`%d` (no index), note that the developer may need positional specifiers, and flag it rather than silently risking a mismatch.

---

## 2. ICU MessageFormat

ICU blocks must stay structurally valid. The categories are keywords, not translatable text. Translate the *content* inside each branch, never the category keywords (`zero`, `one`, `two`, `few`, `many`, `other`) or the structural words (`plural`, `select`, `offset`).

Plural skeleton:
```
{count, plural,
  one {You have {count} message}
  other {You have {count} messages}
}
```
- `#` inside a plural branch is the formatted number; keep it.
- The **set of categories must match what the target language requires** (see section 3), not what the source had. English needs `one`/`other`; Polish needs `one`/`few`/`many`/`other`; Japanese needs only `other`. Add or drop branches accordingly. This is one of the few cases where you change structure, and it's required for correctness.

Select (gender or arbitrary):
```
{gender, select,
  male {He liked your post}
  female {She liked your post}
  other {They liked your post}
}
```
Many languages gender far more than English (adjectives, past participles). A `select` that only the source needed may need to wrap more of the sentence in the target, or you may need to introduce gendered variants the English didn't have. Keep `other` as the fallback.

---

## 3. Plural categories by language (CLDR)

Use the categories the language actually needs. Non-exhaustive but covers common cases:

- **only `other`** (no plural inflection): Japanese, Korean, Chinese, Vietnamese, Thai, Indonesian, Turkish (cardinals).
- **`one` / `other`**: English, German, Dutch, Spanish, Italian, Portuguese, Greek, and most Western European.
- **`one` / `few` / `many` / `other`**: Polish, Russian, Ukrainian, Czech, Croatian/Serbian.
- **`one` / `two` / `few` / `many` / `other`**: Welsh.
- **`zero` / `one` / `two` / `few` / `many` / `other`** (all six): Arabic.
- **`one` / `other`** but with different rules: French treats 0 and 1 as `one`.

When unsure of a target language's exact rule set, state the assumption and recommend verification. Getting plural categories wrong produces visibly broken counts.

---

## 4. Per-format conventions

### Flutter ARB (`intl_en.arb`, `app_en.arb`, etc.)
- JSON object. Each message key has an optional sibling metadata key prefixed `@`: `"greeting": "Hello {name}"`, `"@greeting": { "placeholders": { "name": { "type": "String" } } }`.
- **Only the source/template ARB carries the `@` metadata**; other locales usually contain just the message keys. Mirror whatever the existing target files do, and don't add `@` blocks to a locale file that doesn't use them.
- Placeholders are ICU `{name}`; plurals/gender use ICU syntax inside the value.
- Preserve key order if the file is ordered; keep the same key set as the template.

### i18next / generic web JSON
- Nested objects or flat dot-keys (`"home.cta.primary"`). Match the existing nesting style.
- Interpolation default `{{var}}`; plurals via suffix keys (`key_one`, `key_other`) or ICU depending on config. Inspect sibling keys to detect which.
- Keep JSON valid: escape `"` and `\`, no trailing commas.

### gettext `.po`
- Each entry: `msgid` (source, leave untouched), `msgstr` (your translation). Plurals use `msgid`/`msgid_plural` with `msgstr[0]`, `msgstr[1]`, ordered per the file's `Plural-Forms` header.
- Update the `Plural-Forms` header's `nplurals=`/`plural=` expression to the target language if you create the file; if it's preset, supply exactly that many `msgstr[n]`.
- Preserve `%s`/`%d` (often positional `%1$s`). Don't translate `msgctxt`.

### Apple `.strings`
- `"key" = "value";` per line. Keep the key, the `=`, the trailing semicolon, and quoting. `.stringsdict` (XML plist) handles plurals; edit its `NSStringFormatSpecTypeKey`/category dict structure carefully.
- Tokens are printf `%@`, `%d`, positional `%1$@`.

### Android `strings.xml`
- `<string name="key">value</string>`. Escape `'` as `\'`, `"` as `\"`, `&` as `&amp;`, `<`/`>` as entities. `@` and `?` at the start need escaping.
- Plurals use `<plurals name="...">` with `<item quantity="one|few|many|other">`. Use the quantities the target language needs.
- `%s`/`%1$s` positional args; literal `%` is `%%`. `name` attributes are keys, so never translate them.

### CSV exports (TMS round-trips)
- Typically `key,en,target` columns or one column per locale. Edit only the target-locale column; never touch the key column.
- Preserve quoting/escaping for cells containing commas, quotes, or newlines (RFC 4180: wrap in quotes, double internal quotes). Keep row order and row count.

---

## Quick checklist before saving any file
- Placeholders identical in count and name to the source (repositioned only).
- ICU/plural blocks structurally valid; categories correct for the target language.
- Same key set as the template; nothing renamed or dropped.
- File parses (valid JSON/XML/PO/CSV) and matches the existing file's style.
- Brand/product terms preserved.
- Length-risky strings on tight surfaces flagged.
