# Contributing to ARA 2959 — Home Guardian · Pets

Thanks for helping improve this local-first, trilingual (EN/PT/ES) home and everyday agent. Code, translations, documentation and real pet-safety scenarios are welcome.

## Ground rules
- **Local-first:** the page must keep working offline from `index.html`, with no accounts, no tracking and no network calls for household or pet data.
- **i18n parity:** every user-facing string and document section must exist in English, Português (pt-BR) and Español with the same meaning. Add the three translations in the same change; when you fix wording in one language, check the other two.
- **Real and specific:** prefer concrete safety details (escape routes, toxic hazards, heat plans, emergency kits) over generic placeholder text.
- **Safety first:** guidance is general and never replaces a veterinarian. Never include real door codes, addresses, microchip numbers or health records in examples or tests.

## Running the tests
You need Node.js 20 or newer. From the repository root run:

```sh
node tests/run.mjs
```

The suite checks that `index.html` carries the ARA 2959 identity and role, that the three READMEs exist, and that `docs/banner.svg` is present. CI runs the same command on every push and pull request.

## Making a change
1. Open `index.html` locally and try the flow in all three languages.
2. Keep changes small and focused; one topic per commit.
3. Update `docs/guide.md` and `examples/scenarios.md` when behaviour changes, in EN, PT and ES.
4. Add a line to `CHANGELOG.md` under Unreleased.
5. Run `node tests/run.mjs` before opening a pull request and paste the result in the description.

## Reporting problems
Describe the language, browser, steps to reproduce and what you expected. For pet-safety content errors (for example a toxic food listed as safe), mark the issue as urgent.
