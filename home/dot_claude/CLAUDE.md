# Global Development Guidance

- Read repository-local guidance before making changes.
- Preserve existing architecture and conventions unless the task requires otherwise.
- Keep changes scoped, test behavior that changed, and report commands that could not run.
- Never commit credentials, authentication state, generated sessions, or local environment files.
- Prefer `rg`, `fd`, structured parsers, and repository-provided scripts.
- On Linux hosts (`pluto`, `charon`), keep long-running work inside a named Rex session (`rex new`).
- Never launch the system Google Chrome (`/Applications/Google Chrome.app`, `channel: "chrome"`, or an `executablePath` pointing at it) for Playwright or other browser automation. It triggers macOS "change default browser" prompts. Use Playwright's bundled `chromium` / headless shell; if the browser for that Playwright version is missing, run `npx playwright install chromium chromium-headless-shell` with the same Playwright version the script imports.
