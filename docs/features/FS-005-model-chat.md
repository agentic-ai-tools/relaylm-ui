---
type: Capability
title: "Model chat"
description: "A person chats with the local and cloud models behind the RelayLM router, sees which model answered, and can stop or report a reply."
tags: [feature-spec]
x-fs-id: FS-005
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-4"
x-fs-parent: "FS-001"
x-fs-depends-on: ["FS-003", "relaylm-design@v0.1.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-31"
---

# FS-005 Model chat

Original prompt: [FS-001 prompt](prompts/FS-001.md).

## 1. Context

Chat is the quickest way to see that RelayLM works, and to use a local model without another program. It talks to the router's OpenAI-compatible API, not to the `relaylm` command. "Agents" in the prompt means these models: agents that use tools are not part of the first release.

- Requirement: `relaylm-design:products/desktop-app/requirements.md`
- The key: `relaylm-design:contracts/cli/router-key.schema.json`
- Labels: `relaylm-design:products/desktop-app/branding.md`
- Threats AI-1 to AI-5: `relaylm-design:products/desktop-app/threat-model.md`

## 2. Scope

### In scope

- One conversation at a time, with streamed replies
- Choosing a model, stopping a reply, starting a new chat, and reporting a reply
- The Chat item in the tray menu

### Out of scope

- Saving chats, several chats side by side, files, images, and voice
- Tools, agents, and system prompts that a person sets
- Routing between local and cloud models: `relaylm` does this

## 3. Requirements

- **FS-005.3.1** The person can choose any model that the router lists, except its internal name `local-auto`. `relaylm-auto` is the default and is shown as "Automatic". When it is not listed, the first model is the default.
- **FS-005.3.2** A reply appears as it arrives, and each request contains the earlier messages of the conversation. "New chat" clears them.
- **FS-005.3.3** The core gets the router key only when chat needs it, and sends it only when the last status says that the router is running at that address and the address is loopback. After a 401 it gets the key again and retries once.
- **FS-005.3.4** The key stays in the core's memory. No command returns it to the window, and no log, error, or file contains it.
- **FS-005.3.5** Each reply shows the model name that the router reports for it, and the word Local or Cloud. When the router reports none, the label says "Model not reported", and never Local.
- **FS-005.3.6** Stop closes the request to the router within 1 second. The text so far stays and is marked as stopped.
- **FS-005.3.7** Each request limits the reply to 4,096 tokens, and a reply that reaches the limit says so.
- **FS-005.3.8** A request fails when the router does not accept a connection within 5 seconds, or sends nothing for 5 minutes. A failed request shows a message and Try again, and keeps what the person wrote.
- **FS-005.3.9** Replies show Markdown. HTML in a reply is shown as text, images are never loaded, and an `https` link shows its address and opens in the browser only after a click. Any other address is plain text.
- **FS-005.3.10** A chat request has no tools, and nothing in a reply starts a command.
- **FS-005.3.11** Chats stay in memory until the person starts a new chat or the app ends, and hiding the window keeps them. The app writes no message to disk.
- **FS-005.3.12** "Report this reply" copies the reply to the clipboard only if the person chooses to, warns that reports are public, and opens the report form in the browser. The app sends nothing by itself.
- **FS-005.3.13** When the router is not running, chat says so and cannot send. The tray menu's Chat item opens the chat view in every state.

## 4. Design

**Core.** `src-tauri/src/router.rs` gets the key with `router-key --json`, whose type joins the others in `src-tauri/src/relaylm/contract.rs`, lists models from `GET /v1/models`, and streams `POST /v1/chat/completions`. It sends pieces of text to the window, and it does not follow redirects, so the key cannot leave for another address. `src-tauri/src/tray.rs` gains Chat.

**Local or Cloud.** The router names the model that answered in the response header `x-litellm-model-name`, for example `hosted_vllm/<model>` for a local one and `anthropic/<model>` for a cloud one. The `model` field in the body repeats only the requested name, so the app does not use it. The prefix `hosted_vllm/` means Local, and any other prefix means Cloud. RelayLM's own guides use this header, but the contract does not have it yet, so section 5 covers its absence.

**Interface.** `src/views/Chat.tsx`, `src/components/Reply.tsx`, `src/state/chat.ts`, and a route in `src/App.tsx`. Markdown uses `react-markdown` without its raw HTML plugin and with images turned into their text. Conversation state is in the window, which is hidden and not destroyed when it closes. New text is announced politely to screen readers when the reply is complete, not for each piece.

**Report form.** `.github/ISSUE_TEMPLATE/report-reply.yml` in this repository.

## 5. Security and reliability

- Builds the controls for S-1, I-2, and AI-1 to AI-5 in `relaylm-design:products/desktop-app/threat-model.md`, and the application half of chain C-1. `docs/threat-model.md` gains the boundary between the core and the router.
- Everything in a reply is untrusted, whichever model wrote it.
- A router update could rename the header or its prefixes. The label then says "Model not reported" or Cloud, and never wrongly says Local. FS-005.6.14 finds this before a release.
- Only the 401 case is retried, because a second request can cost cloud credits.
- Rollback: reverting the pull request is enough. Nothing is stored.

## 6. Acceptance criteria

- **FS-005.6.1** Verifies FS-005.3.1. With `relaylm-auto`, `local`, `local-auto`, and `anthropic` listed, the choices are Automatic, `local`, and `anthropic`, with Automatic chosen. Without `relaylm-auto`, the first one is chosen.
- **FS-005.6.2** Verifies FS-005.3.2. Text from the fake router is visible before the reply ends, the second request contains the first question and reply, and the first request after New chat contains only the new message.
- **FS-005.6.3** Verifies FS-005.3.3. `sends_no_key_when_router_not_running`: with a stopped router or an address that is not loopback, a listener there receives no key. A 401 leads to one more attempt with a new key, and a second 401 to an error.
- **FS-005.6.15** Verifies FS-005.3.3. `src-tauri/tests/contract.rs` also reads the contract's `router-key` example and checks it against its schema.
- **FS-005.6.4** Verifies FS-005.3.4. `no_command_returns_the_key`: after a chat and a failed chat, the key is in no command result, event, log line, or file.
- **FS-005.6.5** Verifies FS-005.3.5. `reply_shows_its_model`: the headers `hosted_vllm/a`, `anthropic/b`, and none give "a, Local", "b, Cloud", and "Model not reported".
- **FS-005.6.6** Verifies FS-005.3.6. `stop_closes_the_request`: the fake router sees the connection close within 1 second, and the partial text stays with the mark.
- **FS-005.6.7** Verifies FS-005.3.7. The request has the limit, and a reply that ends because of its length shows the note.
- **FS-005.6.8** Verifies FS-005.3.8. With simulated time, a refused connection and a silent router both end in an error with Try again, and the person's text is still there.
- **FS-005.6.9** Verifies FS-005.3.9. `reply_html_is_shown_as_text` and `reply_images_are_not_loaded`: a script tag is visible as text, an image address receives no request, an `https` link shows its address and opens nothing until it is clicked, and `http` and `javascript` addresses are not links.
- **FS-005.6.10** Verifies FS-005.3.10. `chat_request_has_no_tools`: the request has no `tools` field, and a reply that contains a tool call or a `relaylm` command starts no process.
- **FS-005.6.11** Verifies FS-005.3.9, FS-005.3.10, FS-002.3.13. `chain_reply_script_cannot_run_a_program`: with a reply that holds a script and calls a core command, no process starts. When the script is run in the window on purpose, its call is refused and logged.
- **FS-005.6.12** Verifies FS-005.3.11. After hiding and showing the window the chat is still there, and after a chat no file in the app's folders contains its text.
- **FS-005.6.13** Verifies FS-005.3.12, FS-005.3.13. Report opens the form's address without any of the reply in it, and copies only after the person chooses to. With a stopped router, Send is disabled and the reason is shown, and the tray's Chat item opens the view.
- **FS-005.6.14** Verifies FS-005.3.5. A manual check before each release that changes the RelayLM version: one reply from a local model and one from a cloud model have the right labels.

## 7. Decomposition and dependencies

Needs FS-003 for status and for running `router-key`. Independent of FS-004: both add items to `src-tauri/src/tray.rs` and routes to `src/App.tsx`, so the second one to merge resolves those lines.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-31: created.
- 2027-01-01: approved.
