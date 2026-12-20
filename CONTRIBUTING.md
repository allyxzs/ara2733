# Contributing to ARA 2733 — Fauna Guide · Primates

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for primate fauna guides.

## Ground rules
- **Local-first:** the app must work by opening `index.html` with no server, account, or network. Do not add trackers, remote fonts, or cloud dependencies; tour notes belong on the guide's device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR), and Spanish. Update all three languages, the three READMEs, and `docs/guide.md` where relevant.
- **Guiding ethics:** content must promote distance, quiet observation, no feeding or flash, and respect for local and Indigenous knowledge.

## Development
1. Clone the repository and open `index.html` in a browser.
2. Make focused changes; keep commits small and descriptive.
3. Run the test suite before submitting:

```bash
node tests/run.mjs
```

All checks must pass. CI runs the same command on every push and pull request.

## Pull requests
- Describe what changed and why, in any of EN/PT/ES.
- Mention how you verified tour flows and language switching.
- Update `CHANGELOG.md` for user-visible changes.

## Reporting issues
Include browser, language, steps to reproduce, and tour type involved. Never post precise locations of sensitive primate groups.
