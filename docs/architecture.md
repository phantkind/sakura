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

- **Window.** Draws the interface, holds the chat key and starts the Node.js modules.
- **Node.js modules.** Keep the chats, read attachments and stream answers from the model. The same files run the browser version.
- **Attachments.** Documents may come from strangers, so each one is read in a separate process that cannot write files, start programs or run longer than 30 seconds.
- **Engine.** Ollama listens on 127.0.0.1 on a port of its own and never mixes with another Ollama on the computer.
- **Installer.** One file. It checks downloads against SHA-256 and limits the folder to the current user.
