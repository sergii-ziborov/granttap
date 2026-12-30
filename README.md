# GrantTap

[![App Store](https://img.shields.io/itunes/v/6809739366?label=App%20Store)](https://apps.apple.com/app/id6809739366)
[![npm](https://img.shields.io/npm/v/granttap-mcp?label=granttap-mcp)](https://www.npmjs.com/package/granttap-mcp)

> **Remote control for your AI coding agents. On your iPhone.**

Your agents work on your own computers. GrantTap brings their questions and progress to
iPhone, iPad, Mac and Apple Watch: answer, approve a command and give the next task from anywhere.

<a href="https://apps.apple.com/app/id6809739366"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download GrantTap on the App Store" height="44"></a>

[Website](https://granttap.com) · [Guide](https://granttap.com/guide) · [Your own server](https://granttap.com/server) · [Journal](https://granttap.com/blog) · [Support](https://granttap.com/support)

## What it looks like

| What needs you | Every chat, live | Watch an agent work |
| :---: | :---: | :---: |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/now-dark.webp"><img src="docs/images/now-light.webp" width="230" alt="Now: a command waits for Allow or Deny, a question waits for a reply"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/chat-dark.webp"><img src="docs/images/chat-light.webp" width="230" alt="A chat with an agent, its request and the message field"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/livemap-dark.webp"><img src="docs/images/livemap-light.webp" width="230" alt="Live map of a working chat with its tools, files and agents"></picture> |

| A project and its tasks | The code on one plan | Tokens and limits |
| :---: | :---: | :---: |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/mesh-dark.webp"><img src="docs/images/mesh-light.webp" width="230" alt="A Mesh with its tasks and repositories"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/graph-dark.webp"><img src="docs/images/graph-light.webp" width="230" alt="The code of a project drawn as a plan of files and folders"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/usage-dark.webp"><img src="docs/images/usage-light.webp" width="230" alt="Tokens, chats, tool calls and the limits that are left"></picture> |

| Start a task | Tasks from your voice | Tools and Skills |
| :---: | :---: | :---: |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/newtask-dark.webp"><img src="docs/images/newtask-light.webp" width="230" alt="New Task: project, computer, agent, model and effort"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/voice-dark.webp"><img src="docs/images/voice-light.webp" width="230" alt="Voice Inbox: spoken tasks as cards to run"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/skills-dark.webp"><img src="docs/images/skills-light.webp" width="230" alt="Tools and Skills of a project"></picture> |

<p align="center"><img src="docs/images/watch.webp" width="190" alt="A command waits for Deny or Allow on Apple Watch"><br><em>Approve from Apple Watch</em></p>

Screens of GrantTap 1.0.15 with sample work. No private task is shown.

## What you can do

- **Approve or refuse a command** after seeing its parameters, or let a chat you trust continue by itself.
- **Answer questions** with one choice, several choices or your own words.
- **Read every chat live.** Chats already received stay readable offline.
- **Start a task** in any of your projects and choose the agent, model and effort.
- **Queue the next message** while the agent is busy, with photos, videos and files.
- **Hand a task over** to another agent or computer without losing its history.
- **Set rules** for tools, Skills and shell: allow, ask or deny.
- **See what is left** of each account's limit and continue a chat when it resets.

Claude Code and Codex have the full control path. Cursor, Grok Build, Google Antigravity and
Kimi Code CLI are supported where they allow it.

## Start in three steps

1. Get [GrantTap on the App Store](https://apps.apple.com/app/id6809739366). It needs iOS or iPadOS 15 or later.
2. On the computer where your agents run, with Node.js 22.13 or newer:

   ```bash
   npm install -g granttap-mcp
   granttap setup
   ```

3. Scan the QR code it shows: **Devices → Add a device** in the app.

The [guide](https://granttap.com/guide/en/quick-start) goes through the first connection screen by screen.

## How the pieces fit

```text
 Your computer                    Relay                     Your devices
 coding agents + GrantTap MCP <=> ciphertext only      <=>  GrantTap on iPhone, iPad, Mac
                                  ours or your own          Apple Watch through iPhone
```

| | What it is | Source |
| --- | --- | --- |
| **GrantTap** | the app for iPhone, iPad, Mac and Apple Watch | not published |
| **[GrantTap MCP](https://github.com/sergii-ziborov/granttap-mcp)** | the part that runs beside your agents | public |
| **[GrantTap Relay](https://github.com/sergii-ziborov/granttap-relay)** | the server that passes encrypted messages on | public |

Chats are end-to-end encrypted between your devices and your computers. The relay cannot read
them. You can check that yourself: both parts that carry your data outside the app are public.

## It works without our server

Your agents run on your computers and your chats are kept on your devices. Our relay only helps
them find each other, and you can replace it at any time.

| | Our server | Your own server |
| --- | --- | --- |
| Devices with the app | up to 2 per account | no account limit |
| Computers with agents | up to 2 per account | no account limit |
| Speed | a test server, it can be slow | your server's |
| Price | included | free |
| Wakes a closed app | yes | no, messages arrive when you open GrantTap |

[How to run your own server](https://granttap.com/server): Docker, a domain name and three commands.

## Price

GrantTap is one purchase, USD 7.99 in the US, for iPhone, iPad, Mac and Apple Watch. There is no
subscription and no in-app purchase. The App Store shows your local price. Anyone who downloaded
GrantTap before it became paid keeps it. AI accounts and tokens are separate.

## About this repository

This is the public page of the GrantTap app: what it does, its screens and its license texts. The
app's source code is not published here.

- [Commercial Source License](LICENSE) for copies of the source published earlier
- [End-user license](apps/macos/DESKTOP_EULA.md)
- [Terms](https://granttap.com/terms) · [Privacy](https://granttap.com/privacy) · [Licenses](https://granttap.com/licenses)
- Found a problem? [Support](https://granttap.com/support). A vulnerability? [Security](SECURITY.md).
