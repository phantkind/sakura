# Security

## Design

- **Encryption at rest.** Conversations, the conversation list and the trash are encrypted with AES-256-CBC. HMAC-SHA256 detects modified files.
- **Key management.** The key is generated randomly. Windows protects it under the user's account, macOS stores it in the Keychain, and on Linux it is kept in a file that only the user can read. A recovery key can be exported.
- **Network access.** An ordinary conversation sends no data to the internet. Model downloads and Wikipedia search require the user to enable internet access.
- **Data collection.** There are no accounts, advertising or usage statistics.

## Resolved findings

| Finding | Resolution |
|---|---|
| A 19 KB Word file could block the conversation | Attachments are parsed in a separate, restricted process |
| A 109 KB image could consume over 1 GB of memory | Image dimensions are checked before decoding |
| A library with a system name placed next to the installer could be loaded | Such libraries are loaded only from the Windows system folder |
| An encrypted conversation could be replaced with an unencrypted one | Unencrypted replacements are rejected |
| A command hidden in an attached file could replace the user's question | The question is sent after the file text; small models still fail in some cases |
| fflate 0.8.2 could loop forever on a damaged archive | Updated to 0.8.4, on top of the existing check |
| Another account on the computer could occupy the model runtime port | The owner of the port is verified before connecting |

## Known limitations

- Malware running under the same user account is outside the protection model.
- Generated images and videos, as well as attached files, are not encrypted.
- The installer is not code-signed, so Windows displays a warning.
- No independent security audit has been carried out.
