# Security

- Chats, the chat list and the trash are encrypted on disk with AES-256-CBC. HMAC-SHA256 detects changed files.
- The key is random. Windows protects it under the user's account, and a recovery key can be saved.
- An ordinary chat sends nothing to the internet. Model downloads and Wikipedia search work only after the user switches the internet on.
- No account, no ads, no statistics.

## Found and fixed

1. A 19 KB Word file could freeze the chat. Files are now read in a separate limited process.
2. A 109 KB picture took over 1 GB of memory. Its size is now checked before it is opened.
3. A library with a system name next to the installer could be loaded. Only the Windows folder counts now.
4. An encrypted chat could be swapped for a plain one. Such a file is now rejected.
5. Another account on the computer could take the engine's port. The owner of the port is now checked.

## Limits

- It does not protect from malware running under the same account.
- Created pictures, videos and attached files are not encrypted.
- The installer has no code signature, so Windows shows a warning.
- There has been no independent audit.
