# Copilot instructions

Follow [AGENTS.md](../AGENTS.md) at the repository root: the file map, how Switcher works, the invariants that must never break, and the conventions. In short:

- Plain JavaScript (CommonJS) Electron app; no framework, bundler or TypeScript. No new dependencies without discussion.
- `npm test` must pass. New logic in `core.js` gets a test in `core.test.js`; tests never touch the real home directory or network.
- Tokens never leave the machine except to `api.anthropic.com` and `platform.claude.com`, and are never logged.
- Never refresh the active login or a folder account's login. Swap only `claudeAiOauth` and `oauthAccount`, back up first, and write with `writeAtomic`.
- Every user-visible change gets a line in `release-notes.json`, and README, `docs/FAQ.md` and `llms.txt` stay true.
