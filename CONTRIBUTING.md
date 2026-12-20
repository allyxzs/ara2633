# Contributing to ARA 2633 — Seasons Chronicler · Winds

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions in any of the three languages are welcome; please keep the other two in step (see i18n parity below).

## Ground rules
- **Local-first:** the agent is a single self-contained `index.html`. No accounts, no servers, no trackers, no network calls at runtime. A reader's seasonal chronicle stays on their device; never add sync, analytics or sharing that uploads it.
- **Offline-friendly:** the page must keep working after first load, on a weak connection or none.
- **No build step:** plain HTML/CSS/JS that a reader can open and understand. Do not add bundlers or frameworks.
- **Seasonal honesty:** distinguish climatology (the pattern), weather (this week) and lore (culture). Hemisphere seasons are opposite — never write "summer" without saying whose — and never present the page as a forecast or warning service.

## Running the tests
With Node.js 20 or newer:

```sh
node tests/run.mjs
```

The suite checks that `index.html` is present and self-contained, that all three READMEs exist, and that the trilingual strings stay in parity. CI runs the same command on every push and pull request (`.github/workflows/ci.yml`). Please run it locally before opening a pull request and paste the result in the PR description.

## i18n parity (EN / PT / ES)
- Every user-visible string exists in English, Portuguese and Spanish. Adding a key in one language means adding it in all three, in the same commit.
- Keep `README.md`, `README.pt-BR.md` and `README.es.md` structurally parallel: same sections, same order, same facts.
- The same applies to `docs/guide.md` and the summaries in `examples/scenarios.md`.
- Season and wind names carry local culture (Mistral, Harmattan, Pampero, Santa Ana). Keep the proper name, gloss it in each language, and keep solstice/equinox dates consistent across languages.

## Making a change
1. Fork and branch from `main`.
2. Make one focused change per commit, with a clear imperative message (for example, `Add Harmattan season notes`).
3. Run `node tests/run.mjs`.
4. Open a pull request describing what changed, why, and how you checked it in all three languages.

## Content contributions
New seasonal scenarios, chronicle prompts, phenology signs and corrections are especially welcome. Date your observations, name the hemisphere and place type, and separate what you saw from what you inferred.

## Reporting problems
Open an issue with the page or file, your language, what you expected and what happened. For translation problems, quote the exact string and suggest the replacement.
