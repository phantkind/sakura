<img src="assets/banner.jpg" alt="Sakura. Your AI. Your hardware. Your privacy." width="100%">

# Sakura

**A private AI assistant for Windows that runs entirely on the user's own hardware. Versions for macOS and Linux are in beta.**

Sakura is a desktop application for working with local language models. Once a model has been downloaded, it operates without an internet connection, an account or a cloud service, and all conversations are encrypted on disk. The project went from concept to a working application in three working days.

## Product video

<a href="https://phantkind.github.io/sakura/"><img src="assets/film-promo.jpg" alt="Watch the 32 second product video" width="100%"></a>

*[Watch the video](https://phantkind.github.io/sakura/), 32 seconds, with sound*

## Interface

<img src="assets/home-white.webp" alt="Home screen in the White Sakura theme" width="100%">

| Sakura at night | Black | Graphite |
|:---:|:---:|:---:|
| <img src="assets/theme-night.webp" alt="Sakura at night theme"> | <img src="assets/theme-black.webp" alt="Black theme"> | <img src="assets/theme-graphite.webp" alt="Graphite theme"> |

| Conversation with the glass effect | Conversation in the night theme |
|:---:|:---:|
| <img src="assets/chat-glass.webp" alt="Conversation with the frosted glass effect"> | <img src="assets/chat-night.webp" alt="Conversation in the night theme"> |

## Key features

- **Local inference.** Models run on the user's processor or graphics card.
- **Long conversation memory.** The model receives as much of the conversation as fits into its memory, up to 16,384 tokens on computers with 16 GB of RAM, and the window says when the beginning no longer fits.
- **Document and image input.** Supports text documents of up to 24,000 characters (12,000 with less than 16 GB of RAM), spreadsheets, PDF files and photos. Photos work with any selected model that supports images.
- **Image and video generation.** Pictures and short clips are created on the same computer (Windows only).
- **Model catalogue.** Search across Ollama, Hugging Face, ModelScope and GitHub.
- **Encrypted storage.** Conversations are protected with AES-256 and can be restored with a recovery key.
- **Localisation.** 15 widely spoken interface languages in a drop-down menu: English, Chinese, Hindi, Spanish, French, Portuguese, Russian, Indonesian, German, Japanese, Turkish, Korean, Italian, Polish and Ukrainian.

## Platforms

| Platform | Form | Status |
|---|---|---|
| Windows | Desktop application with its own installer | Main version, all features |
| macOS 14 or later | Application in its own window, for Apple silicon and Intel | Beta, without image and video generation |
| Linux | Page in the browser, served from the same computer | Beta, without image and video generation |

All three share the same themes and 15 languages. Conversations are encrypted on each of them.

## Installation on Windows

| Welcome | Progress |
|:---:|:---:|
| <img src="assets/installer-welcome.webp" alt="Installer, welcome page"> | <img src="assets/installer-progress.webp" alt="Installer, progress page"> |

The application takes about 3 MB; models are downloaded separately. A custom installer handles installation, updates, relocation and removal, and can use an existing Ollama installation. The installer is available in English and Russian.

## Technical overview

| Component | Technology |
|---|---|
| Windows interface and installer | C#, WPF |
| macOS window | Swift, WebKit |
| macOS and Linux interface | HTML, CSS, JavaScript |
| Conversations, attachments, model management | Node.js |
| Model runtime | Ollama |

Further reading: [Architecture](docs/architecture.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Changelog](CHANGELOG.md)

## My role

I initiated the project and was responsible for the product concept, requirements, design decisions, manual testing and final acceptance. The code was written by AI assistants under my direction.

| Mykhailo Makhrov | ChatGPT | Claude |
|---|---|---|
| Concept, product decisions, testing, acceptance | Concept development, early versions, layouts, visuals | Implementation, installer, encryption, automated tests, security review |

Issues I identified during manual testing include a window freeze on theme change, a layout shift in small windows and the lack of a way to return from the trash. All of them have been resolved.

## Source code

The source code is kept in a private repository. Access for employers is available on request: phantkindw@gmail.com.

© 2026 Mykhailo Makhrov. All rights reserved.
