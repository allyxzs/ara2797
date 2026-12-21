# Contributing to ARA 2797 — Wildlife Chronicler · Frogs & Toads

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife chronicling agent.

## Ground rules
- **Local-first:** core features work offline from `index.html`; no account, no tracking, no network calls. Chronicle entries stay on the device unless exported.
- **i18n parity:** every user-facing string and document section exists in English, Portuguese and Spanish, changed together in one pull request (README.md, README.pt-BR.md, README.es.md, `docs/guide.md`).
- **Honest natural history:** tentative identifications stay marked tentative; location privacy is the default.
- **Small, focused commits:** one logical change per commit, clear message.

## Development
1. Clone and open `index.html` — no build step.
2. Make your change, keeping EN/PT/ES in parity.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   CI (`.github/workflows/ci.yml`) runs the same command on push and pull requests with Node 20.
4. New features need a check in `tests/run.mjs` and a note in `CHANGELOG.md`.

## Documentation
Usage: `docs/guide.md` (trilingual). Examples: `examples/scenarios.md` (English with PT/ES summaries). Keep `docs/banner.svg` in sync with the agent name and theme.

## Pull requests
Describe what changed, why, and how you tested it (`node tests/run.mjs` output). By contributing you agree your work is licensed under the repository LICENSE.
