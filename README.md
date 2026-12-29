# Literary Universe intl-web

[![Translate](https://img.shields.io/badge/translate-Literary%20Universe-1abc9c)](https://translate.literaryuniverse.com/)

Localization for the Literary Universe web app. This repository holds the strings
for every language, English included.

To improve a translation, use our
**[translation page](https://translate.literaryuniverse.com/)**. Sign in with
GitHub; it commits your changes to this repository, so you don't need to know Git.

Questions or a mistake in the source text? [Open an issue](https://github.com/LiteraryUniverse/intl-web/issues/new/choose).

## Structure

Everything is **JSON** (there are no `.js` source files anymore):

- `en/<module>.json` — the English **source of truth**.
- `<locale>/<module>.json` — the translations. Every locale has the same modules
  and the same keys as English.
- `<locale>/index.json` — **generated, do not hand-edit.** The merged runtime
  bundle the app fetches. Regenerated and committed by CI (`build-index`
  workflow) on every push to `master`.
- 9 namespaces are kept **out** of `index.json` and lazy-loaded on demand:
  `faq`, `comparisons`, `signup`, `the_way`, `cookieconsent`, `tours`,
  `eventSignup`, `sharingCanvas`, `arcs`.

## Changing strings

A change to English is finished only when every locale has it:

1. Add or change the key in `en/<module>.json`.
2. Add or change the same key in every other locale, translated. Don't leave the
   English text as a placeholder.
3. Remove a deleted key from every locale.
4. Validate the locales you changed (see [Validation](#validation)).

Pull before you push: the translation page commits to `master` too.

## Build

`scripts/buildIndex.mjs` is the single source of truth for merging
`<module>.json` → `<locale>/index.json` (deterministic, zero-dependency Node).
It runs in CI here and, via a thin shim, as the app's `npm run
intl:export-public` / `prestart`. Never edit `index.json` by hand.

## App integration

Consume the 9 isolated namespaces through the centralized loaders in
`app/imports/i18n/isolatedLoaders.ts` rather than importing the JSON directly:

- `loadFaqMessages(locale)`
- `loadComparisonsMessages(locale)`
- `loadSignupMessages(locale)`
- `loadTheWayMessages(locale)`
- `loadCookieConsentMessages(locale)`
- `loadToursMessages(locale)`
- `loadEventSignupMessages(locale)`
- `loadSharingCanvasMessages(locale)`
- `<IsolatedIntl namespace="arcs">` (`app/imports/i18n/IsolatedIntl.tsx`) for the arc templates

Everything else is served from the per-locale `index.json` bundle.

## Validation

`node scripts/validateLocale.mjs <locale>` (e.g. `ar-SA`) checks a locale
against the English source: key parity (missing/obsolete), empty values,
value types and top-level ICU placeholder parity. Run it for every locale you
change; ICU *compilation* is covered by the apps' test suites.

Arabic (`ar-SA`) is the first RTL locale and the canonical target for all
`ar-*` browser tags: the main app maps every Arabic variant to this single
translation set.

## Resources

* [Message Syntax (FormatJS)](http://formatjs.io/guides/message-syntax/)
* [ICU MessageFormat guide](http://userguide.icu-project.org/formatparse/messages)
* [CLDR plural rules](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html)
