# Contributing to ARA 3036 — Storyteller · Creatures

Thanks for helping the Storyteller. Local-first, trilingual (EN/PT/ES), single-page: no account, server, tracking, or build step.

## Ground rules
- **Local-first:** no network calls, analytics, accounts, or external assets. State under the `ara3036:` localStorage prefix.
- **i18n parity:** every user-facing string in English, Portuguese (Brasil), and Spanish. Update all three READMEs together.
- **Honest limits:** stories are fiction and creative support, never therapy, diagnosis, or factual natural history.
- **One file:** app in `index.html`; docs in `docs/`, examples in `examples/`, tests in `tests/`.

## Before you commit
```bash
node tests/run.mjs
```
Checks required files, trilingual parity, storage prefix, and honest-limits wording. CI runs the same on push and pull request.

## Making changes
1. Open `index.html`; try EN, PT, and ES.
2. Keep edits small and specific to Storyteller/Creatures; no generic filler.
3. New facts or quiz items need all three languages and must stay searchable.
4. Update `CHANGELOG.md`, plus `docs/guide.md` and `examples/scenarios.md` when usage changes.
5. Re-run `node tests/run.mjs`; describe the change plainly.

## Accessibility
High contrast, visible focus, keyboard-reachable controls; language switching must not lose place or progress.
