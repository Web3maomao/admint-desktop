# AdMint Desktop — switch AI models in one coding session

English · [简体中文](README.zh-CN.md) · [Bahasa Indonesia](README.id.md)

[Download for Windows or macOS](https://www.admint.si/desktop#download) · [Watch the 30-second demo](https://www.admint.si/guides/en/desktop-video.html) · [Setup guide](https://www.admint.si/guides/en/byok-ai-client.html)

AdMint Desktop is a multi-model AI coding assistant. Connect your own API key (BYOK) or use the AdMint gateway. Ask one model to explain a function, then switch to another to propose tests without starting a new conversation.

[![AdMint Desktop workspace with the model selector open](https://www.admint.si/media/showcase/en/workspace-switcher.png)](https://www.admint.si/guides/en/desktop-video.html)

## Install and try it

1. Use the official download page. Choose Windows x64 or the available Mac DMG for Apple silicon (arm64) or Intel (x64). Check the release notes and any published checksum. If your OS warns about the publisher, verify the package before proceeding.
2. For the AdMint gateway, start sign-in in the app and confirm the device in your browser. For a custom provider, use its own endpoint and key. Check pricing before making a request.
3. Open a test project, type `@` to reference a non-sensitive file and preview local redaction. Ask: **Which inputs would make this function fail? Do not edit files.**
4. Switch models in the same conversation and ask: **Write a test for the first case. Show the diff only.** Review before applying changes. Context limits and tools vary; included history may reach the new provider.

## More workflows

- [Switch models](https://www.admint.si/guides/en/switch-models.html) — keep a short handoff when working near a context limit.
- [Import Claude Code or Codex App sessions](https://www.admint.si/guides/en/session-import.html) — start with a single local conversation and verify its working directory.
- [Work over SSH and SFTP](https://www.admint.si/guides/en/ai-ssh.html) — confirm the host and directory with a read-only task before allowing writes.
- [Use the API directly](https://github.com/Web3maomao/admint-api-examples) — six client examples and an offline token cost calculator.

## Support and scope

This repository contains product documentation and public feedback, **not the desktop source code or installers**. The MIT license of the separate API examples does not cover the desktop app.

[Report a reproducible issue](https://github.com/Web3maomao/admint-desktop/issues/new) with the app version, OS, architecture, steps, expected result and actual result. Issues are public. Never include keys, server addresses, private code or raw logs. For account or security questions, contact [support](mailto:support@admint.ai) privately.
