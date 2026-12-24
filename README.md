<img src="assets/banner.jpg" alt="Sakura. Your AI. Your hardware. Your privacy." width="100%">

# Sakura, local AI for Windows

**A free, private AI chat with a calm interface. It runs on your own computer.**

You download a model once and keep chatting without internet. There is no account and no cloud service. Chats are encrypted on the disk. From concept to working desktop application in 3 working days.

## Film

https://github.com/user-attachments/assets/1d2f980a-543c-4104-bbfd-be5a6cd53736

*Promo, 32 seconds, with sound*

## Interface

<img src="assets/home-white.webp" alt="Home screen in the White Sakura theme" width="100%">

| Sakura at night | Black | Graphite |
|:---:|:---:|:---:|
| <img src="assets/theme-night.webp" alt="Sakura at night theme"> | <img src="assets/theme-black.webp" alt="Black theme"> | <img src="assets/theme-graphite.webp" alt="Graphite theme"> |

| A chat with the glass effect | The same chat at night |
|:---:|:---:|
| <img src="assets/chat-glass.webp" alt="Chat with the frosted glass effect"> | <img src="assets/chat-night.webp" alt="Chat in the night theme"> |

## What it does

- **Answers offline.** The model works on your processor or graphics card.
- **Reads files.** Documents, tables, PDF and photos.
- **Creates pictures and short videos** on the same computer.
- **Finds models** from Ollama, Hugging Face, ModelScope and GitHub.
- **Protects chats** with encryption and a recovery key.
- **Speaks** English, Russian and German.

## Installation

| Welcome | Progress |
|:---:|:---:|
| <img src="assets/installer-welcome.webp" alt="Installer, first page"> | <img src="assets/installer-progress.webp" alt="Installer, progress"> |

The app itself takes about 3 MB, models download separately. The installer can also update, move and remove Sakura, or use an Ollama that is already there. Its pages are in Russian for now.

## How it is built

C# and WPF for the window, Node.js for chats and files, Ollama for the models.

[Architecture](docs/architecture.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Changelog](CHANGELOG.md)

## My role

I came up with Sakura, set the goals, made the product decisions, tested it by hand and approved the result. The code was written by AI assistants under my direction.

| Me | ChatGPT | Claude |
|---|---|---|
| Idea, decisions, testing, approval | Concept, early versions, layouts, pictures | Code, installer, encryption, tests, security review |

Some problems I found by using it: the window froze when the theme changed, a heading moved in small windows, there was no way back from the trash. All of them are fixed.

## Source code

The code is in a private repository. I can open access for an employer or show it on a call.

© 2026 Mykhailo Makhrov. All rights reserved.
