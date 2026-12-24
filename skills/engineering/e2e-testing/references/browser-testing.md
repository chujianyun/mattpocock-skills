# Browser acceptance

## Tool selection

Follow this priority order for web acceptance:

1. **Reuse existing web E2E suites first**: keep and extend existing Playwright, Cypress, or project-native web E2E suites instead of switching tools.
2. **Prefer `ego-browser` when available (no existing suite)**: check whether the `ego-browser` skill is installed and ready (follow its `SKILL.md` bootstrap instructions, such as running `ego-browser skill`). Use it for desktop web acceptance against the real app route, verifying visible outcomes, persistence across reloads, console/network health, and capturing screenshots.
   - **Isolation and safety**: never clear global browser profile cookies, cache, or storage; do not modify unrelated tabs or personal accounts; use a dedicated space/window and synthetic test accounts where possible; only reuse an existing logged-in session when explicitly required by the acceptance scope, and redact any sensitive data before retaining screenshots or logs.
   - **Evidence discipline**: ad-hoc clicking is not acceptance. Execute mapped cases one by one and record the URL, steps, commands, observed UI/network/console results, and screenshots in the acceptance report.
3. **Fallback or upgrade to Playwright Test**: use `@playwright/test` when:
   - `ego-browser` is not installed or unavailable;
   - the task or repository requires committed, repeatable automated regression tests or CI execution;
   - the scope requires mobile web emulation, multi-browser compatibility matrices, strict per-worker state isolation, or Electron (`_electron`) testing.

A specific MCP server is not required for either path.

## Setup and scope

Server readiness and build-identity checks apply to both `ego-browser` and Playwright. Start a task-owned server through the project's lifecycle (or Playwright `webServer` when using Playwright); check readiness and identity before reusing a running server. A stale server can make a fixed build look broken or a broken build look fixed. Use the actual application route and matching backend build, not a test-only page that avoids the delivered UI.

When using Playwright Test, reuse existing Playwright config, fixtures, projects and package scripts. With no setup, add the smallest `@playwright/test` configuration and Chromium project. Extend the browser/device matrix only for required compatibility targets.

Label Playwright device profiles as **mobile web emulation**. They do not execute iOS or Android native apps or certify physical-device browser behavior. Read the iOS/Android reference for required real-device web tests.

## Outcomes, locators and waiting

Visible-outcome verification, persistence checks and explicit readiness conditions apply to both `ego-browser` and Playwright runs. The locator and waiting snippets below apply when writing Playwright Test cases.

Prefer role and label locators; use a stable test ID when semantics do not identify the control. Narrow ambiguous matches using business context. Extract page objects only for existing conventions or meaningful repetition.

Use awaited web-first assertions for visible outcomes. Register event/response waits before the action that triggers them:

```typescript
const savedResponse = page.waitForResponse(response =>
  response.url().endsWith('/api/notes') &&
  response.request().method() === 'POST'
);
await page.getByRole('button', { name: 'Save' }).click();
expect((await savedResponse).status()).toBe(201);
await page.reload();
await expect(page.getByText('Acceptance note', { exact: true })).toBeVisible();
```

Assert the user-visible result even if a network assertion passes. Fixed sleeps and generic `networkidle` waits are not readiness checks. Use a specific state or bounded polling instead. Keep real application API calls in full-stack journeys; label mocked API cases as isolated UI coverage.

## Auth, data and evidence

- Reuse auth state for non-login cases, isolating roles and mutable accounts per worker (and per space/window with synthetic accounts in `ego-browser`, without altering global profile data). Exercise real login when it is an acceptance criterion. Keep state files out of version control and report attachments.
- Create fixtures through existing APIs where appropriate, but exercise the UI action under test through the UI. Clean task-owned data even on failure.
- Capture meaningful result states and UI failures when accessible. For Playwright, configure failure screenshots and traces using the installed Playwright version. Use synthetic accounts; traces may contain credentials even when screenshots are masked. Retain only sanitized evidence, or explain why a raw trace is omitted.
- Preserve the first failure when a retry passes. Report it as flaky until investigated; skipping/quarantining a required case leaves an acceptance gap.
- Use runner JSON/JUnit output when already available and HTML reports as optional supporting artifacts. The Markdown acceptance report remains the deliverable.

## Electron

Playwright's `_electron` support is experimental. Use the actual Electron build/entry point and await the intended window. A renderer assertion does not verify a native menu, permission prompt, file dialog or OS integration. Record any native API stubs as a coverage boundary and use native tooling for required OS behavior. Close only the Electron instance launched by the test. Read the macOS reference for build identity and native testing prerequisites.

Primary references: [best practices](https://playwright.dev/docs/best-practices), [emulation](https://playwright.dev/docs/emulation), [authentication](https://playwright.dev/docs/auth), [retries](https://playwright.dev/docs/test-retries), [Electron](https://playwright.dev/docs/api/class-electron).
