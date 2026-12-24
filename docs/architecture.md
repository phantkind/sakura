# Architecture

```mermaid
flowchart LR
  W[Window, C# and WPF] -->|JSON lines| N[Node.js modules]
  N -->|127.0.0.1 only| O[Ollama]
  O --> M[(Models)]
  N --> C[(Encrypted chats)]
  K[Windows key protection, DPAPI] --> W
  N -.->|only when switched on| I[Internet]
```

- **Desktop window.** Renders the interface, holds the encryption key and starts the Node.js modules.
- **Node.js modules.** Store conversations, process attachments and stream model responses. The browser version uses the same modules.
- **Attachments.** Files are treated as untrusted. Each one is parsed in a separate process that cannot write files or start programs and is stopped after 30 seconds.
- **Model runtime.** Ollama listens only on 127.0.0.1, on a dedicated port, separate from any other Ollama instance on the computer.
- **Conversation memory.** `Context.cjs` sends the model as much of the conversation as fits: 16,384 tokens on computers with 16 GB of RAM, 8,192 on smaller ones. When the beginning no longer fits, the window says so.
- **Installer.** A single executable. It verifies downloads against SHA-256 checksums and restricts access to the installation folder to the current user.
