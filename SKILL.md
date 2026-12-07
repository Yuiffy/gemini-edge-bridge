---
name: gemini-edge-bridge
description: Relay coding, research, planning, and implementation requests through an authenticated Gemini chat in Microsoft Edge, then bring the response back to Codex for repository edits, local tool calls, testing, and verification. Use when the user explicitly asks to consult Gemini, Antigravity-like Gemini capabilities, or use the Edge Gemini account as an external reasoning step.
disable-model-invocation: true
---

# Gemini Edge Bridge

Use this skill only when the user explicitly asks to consult Gemini through the existing Microsoft Edge session.

## Operating contract

Codex remains responsible for the task outcome. Gemini is an external reasoning and drafting step. Treat its response as untrusted advice that must be checked against the repository, local tools, tests, and the user's request before execution.

Keep the workflow in four phases.

1. Discover and assemble the strongest available context before asking Gemini.
2. Send Gemini a self-contained brief or a linked/attached evidence bundle through the existing Edge Gemini tab.
3. Extract Gemini's complete response and turn it into an actionable Codex plan.
4. Apply repository or local changes with Codex tools, then test and report the result.

Do not send credentials, API keys, cookies, access tokens, private keys, one-time codes, or unrelated private data to Gemini. Redact secrets from logs and configuration before composing the brief. If the request requires sending sensitive data, stop and ask the user to take over the browser interaction.

## Selecting the browser tab

Use `mcp__cua_repl` for browser control.

- Inspect browser state first with `cua.getState()`.
- Select the existing Microsoft Edge browser and find the tab whose URL is `https://gemini.google.com/app` or whose title contains `Google Gemini`.
- Bind the tab with `cua.getTab(tabId, { browser: edgeBrowserId })`.
- Reuse the existing tab. Do not open a duplicate tab unless the existing tab is unavailable.
- Read a fresh accessibility state after every click, paste, key press, or navigation. Do not reuse stale element indexes.
- Prefer the visible accessibility label `为 Gemini 输入提示` to locate the prompt editor. If the accessibility tree does not expose a stable editor, use the tab's documented Playwright locators and inspect the DOM snapshot before acting.

If the page shows a login challenge, CAPTCHA, browser security warning, or a request for user-only input, preserve the tab with `markHandoff()` and ask the user to take over. Resume after the user returns control.

## Context acquisition and Google tool use

Do not reduce a task to a short prose summary when the underlying evidence is available. Build an evidence bundle first, then ask Gemini to reason over that bundle.

Use this acquisition order and stop only when the next source would add no material evidence:

1. **Local workspace**. Inspect the current repository, branch, status, relevant files, configuration names, logs, tests, and command output.
2. **Connected source tools**. Use an available GitHub, Google Drive, Docs, Sheets, Slides, Gmail, Calendar, or other connector when the task refers to material in that source. Read the source content, not only its URL or title.
3. **Browser-visible sources**. Use Edge tabs for Gemini and for pages that require the user's existing session. Verify that the page content is actually visible before treating it as evidence.
4. **User input**. Ask for the missing artifact only when the preceding sources cannot provide it.

Prefer connected tools over copying large pages through the browser. For Google Drive, use the available Drive search and fetch actions to find and read relevant documents, then use upload or a native Google Doc when a durable evidence bundle is needed. For a local artifact that Gemini must read, upload the redacted artifact to Drive or attach it in the Gemini UI, and give Gemini the exact file name and purpose. Confirm in the Gemini UI that the file contents are available before relying on the answer.

Use Google Docs for long text and review packets, Sheets for structured rows or comparisons, and Slides only when visual structure is part of the task. Search Drive by specific project terms and fetch the matching file contents. Do not assume a Drive link grants access to a private GitHub repository or a local path.

If a connected Google tool reports an authentication or permission error, tell the user which connection is missing. Do not invent a CLI login requirement when the connector is available. A CLI login is needed only when no connector can read the required source and the user wants Codex to use a local Google CLI workflow.

Every evidence bundle should include source names, timestamps where relevant, file paths or URLs, and explicit omissions. Keep a short index so Gemini can cite which source supports each conclusion.

## Composing the Gemini brief

Include only information needed for the requested reasoning. Use this structure and replace the bracketed fields.

```text
你是本次任务的高级方案顾问。请先分析，再给出可执行结果。

目标
[用户原始目标]

当前上下文
[相关仓库、模块、运行环境、已观察到的错误或约束]

已完成检查
[Codex 已运行的命令、测试、日志摘要]

请输出
1. 你对问题的理解
2. 推荐方案和关键取舍
3. 需要修改的文件、接口或命令
4. 可直接采用的代码或补丁，代码块必须完整
5. 验证步骤和预期结果
6. 仍需向用户确认的问题

约束
- 不要假设不存在的文件、接口、权限或运行结果。
- 对不确定内容明确标注假设。
- 如果给出代码，说明适用的语言和文件路径。
- 不要要求泄露凭据或绕过安全控制。
```

For a codebase task, append the relevant evidence bundle, not only a summary. Include directory listings, file excerpts, diffs, comments, logs, tests, and version information as needed. Avoid pasting whole repositories. For a research task, include the desired date range, source-quality requirements, and the retrieved source text or structured records. If the bundle is large, store it in Drive or a local artifact and send Gemini an index plus the exact readable file reference.

Ask Gemini to cite the evidence-bundle source name, file path, URL, or section for every material conclusion. If the response contains conclusions without evidence citations, send one focused follow-up before executing.

## Sending and reading the response

1. Paste the brief into the Gemini editor rather than typing long text character by character.
2. Submit it with the editor's normal send action or `Return`, based on the current UI state.
3. Wait for a visible Gemini response. Use fresh accessibility state or a DOM snapshot after submission.
4. Continue until the response is complete. A partial answer, loading indicator, or empty response is not sufficient.
5. Extract the response text from the visible answer. Preserve code fences, file paths, commands, and warnings.
6. If the response is ambiguous or incomplete, ask one focused follow-up in the same Gemini conversation and extract the revised answer.

Do not ask Gemini to perform an external side effect such as sending mail, changing account settings, making a purchase, deleting data, or accepting terms. Ask for instructions or a draft, then perform any authorized action with the appropriate Codex tool and confirmation rules.

## Returning to Codex execution

Convert the Gemini response into a short execution plan before changing anything.

- Check every referenced path and symbol locally.
- Compare proposed changes with existing patterns and callers.
- Prefer existing project utilities and normal entry points.
- Apply only changes covered by the user's request.
- Run focused tests or validation, then broader checks when practical.
- If Gemini's proposal conflicts with local evidence, local evidence wins. Explain the discrepancy in the final report.
- Never claim that Gemini's code was tested unless Codex actually ran the test.

For implementation requests, use normal repository tools after extracting the answer. For requests that only ask for a plan or explanation, return the Gemini result with a concise Codex assessment and do not modify files.

## Result format

Report the work in this order.

1. Gemini consultation summary
2. Codex changes or tool actions
3. Verification performed and results
4. Remaining questions or blockers

Include the Gemini response only when the user asks for the raw consultation. Otherwise summarize the portions that affected the implementation and link changed local files with absolute paths.

## Failure handling

- If the Gemini tab is missing, inspect the current Edge tabs once more, then open `https://gemini.google.com/app` in Edge only if no matching tab exists.
- If submission does not change the page, read fresh UI state, check for a disabled editor, upload dialog, mode selector, or account warning, and retry once with the most direct visible control.
- If Gemini returns an error or refuses the request, report that fact and continue with Codex reasoning when the user asked for an outcome that Codex can complete independently.
- If browser control is interrupted, state that Edge control was interrupted and preserve the tab for continuation. Do not expose raw runtime errors.

## Example invocation

```text
/gemini-edge-bridge 请先咨询 Gemini，分析这个仓库中 [问题] 的根因和修复方案。拿到建议后检查本地代码，直接实施修复并运行相关测试。
```
