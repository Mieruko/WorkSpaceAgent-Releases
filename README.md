# WorkSpaceAgent

[![Latest release](https://img.shields.io/github/v/release/Mieruko/WorkSpaceAgent-Releases?style=flat-square&color=18c4dc)](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Mieruko/WorkSpaceAgent-Releases/total?style=flat-square&color=18c4dc)](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases)
![Windows 10 / 11 x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-111111?style=flat-square)
![Antigravity](https://img.shields.io/badge/Antigravity-8B5CF6?style=flat-square)

Windows desktop app for running Claude Code, Codex, Antigravity and shell terminals side by side, with task boards, shared project memory, scheduled routines and Swarm coordination.

This repository distributes Windows installers and release notes. The [current source](https://github.com/Mieruko/WorkSpaceAgent) is available under the [PolyForm Noncommercial License 1.0.0](https://github.com/Mieruko/WorkSpaceAgent/blob/main/LICENSE). Check the terms shipped with older releases separately.

[Source code and build instructions](https://github.com/Mieruko/WorkSpaceAgent) · [Hướng dẫn tiếng Việt](https://github.com/Mieruko/WorkSpaceAgent/blob/main/README.vi.md) · [First project](https://github.com/Mieruko/WorkSpaceAgent#first-project)

## Introduction video

A 46-second introduction to WorkSpaceAgent. Click the animated preview to open the full 1080p video with sound.

[![WorkSpaceAgent — animated introduction preview](assets/intro-preview.gif)](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/download/v0.1.0/workspaceagent_3d_46s.mp4)

[Watch or download the full video (1080p, MP4)](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/download/v0.1.0/workspaceagent_3d_46s.mp4)

## Download

**[WorkSpaceAgent 0.1.5 for Windows x64](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/download/v0.1.5/WorkSpaceAgent-0.1.5-win-x64.exe)** · [Release notes](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/tag/v0.1.5) · [SHA-256](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/download/v0.1.5/SHA256SUMS.txt) · [Application source](https://github.com/Mieruko/WorkSpaceAgent-Releases/releases/download/v0.1.5/WorkSpaceAgent-0.1.5-source.zip)

This update gives each terminal pane its own MCP credential and keeps permissions separate for new Codex profiles. Review the permissions of existing profiles in **Accounts** after updating.

> [!IMPORTANT]
> The Windows installer and app are **unsigned**. Windows may show an unknown publisher warning. Verify the SHA-256 before installing.

## Requirements

- Windows 10 or 11, 64-bit.
- Install and sign in to the agent CLIs you want to use (`claude`, `codex`, or `agy`). The installer does not include your CLI accounts or subscriptions.
- Git is required for task worktrees and merge workflows. Node.js 20 or newer is recommended for agent CLI and MCP support.

## Install

Open PowerShell in the download folder and run the following command.

```powershell
Get-FileHash .\WorkSpaceAgent-0.1.5-win-x64.exe -Algorithm SHA256
```

Expected SHA-256 for the Windows installer

```text
2bf2f68882dd1b7b6925b000bf5bdeaeb0bf9981d14d28d1f0f63c426d932de4
```

If the hash differs, stop and check the download. Once it matches, save your work, close WorkSpaceAgent and run `WorkSpaceAgent-0.1.5-win-x64.exe`. The installer sets up the app for the current Windows user.

Personal workspaces, accounts, sessions and Memory notes are not included in the installer.

## Feedback

Report bugs or request features through this repository's Issues. Do not attach credentials or private workspace data.
