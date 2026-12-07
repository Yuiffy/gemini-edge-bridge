# Gemini Edge Bridge reference

## Tab discovery checklist

- Call `cua.getState()`.
- Select the browser entry whose name is `Edge` and type is `extension`.
- Search its tabs for URL `https://gemini.google.com/app` or a title containing `Google Gemini`.
- Bind the selected tab with `cua.getTab(tabId, { browser: edgeBrowserId })`.
- Request `getAXState({ disableDiffing: true })` when the first state is needed. After interactions, use a fresh `getAXState()`.

## Current Gemini UI signals

The known Gemini UI exposes an editable text entry with the accessible description `为 Gemini 输入提示`. The page also exposes the account menu and a normal conversation send flow. UI labels can change, so always inspect the current state before using an index or locator.

## Consultation quality checks

Before execution, verify that the answer contains enough detail to identify affected files, assumptions, and validation steps. If any of those are missing, ask Gemini one targeted follow-up instead of guessing.

## Evidence bundle minimum

For any task, the bundle should contain the source index, relevant raw evidence, timestamps where they matter, and an explicit list of omitted material. A prose summary is an index, not a substitute for the underlying evidence.

Google Drive, Docs, Sheets, and Slides can provide a durable evidence layer when the browser prompt is too small. The connected Drive actions support search, fetch, native document creation, and local-file upload. They do not grant Gemini access to a private repository or a local path by themselves. Verify that Gemini can read each referenced file before using the answer as evidence.

If the connected Google tool is unavailable or returns an authentication error, report the exact missing connection. Ask the user to connect Google Drive or sign in through the existing Edge session. Only propose a Google CLI login when the user specifically wants a CLI-based fallback and no connector can perform the required read.
