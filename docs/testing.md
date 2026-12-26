# Testing

Test environment: one computer with Windows 11 and an NVIDIA RTX 3060. The macOS version was tested on a GitHub-hosted Mac with macOS 15 and Apple silicon. All conversations used in the tests are fictional.

| Area | Result |
|---|---|
| Buttons and navigation in small and large windows | 23 of 23 checks passed |
| Random input | 500 actions in a row, no crashes |
| Interface in 15 languages | Every phrase present, selection and saving passed |
| Corrupted settings, forged conversations, missing files | Handled correctly |
| Theme switching with glass and strong blur | 0.08 to 0.22 s in 23 of 24 switches, 0.53 s once, previously about 1 s |
| Memory in a conversation of 58 messages | Llama 3.2 3B and Phi-4 mini recalled the first message |
| Photo with a model that supports images | Passed with Qwen3-VL 2B; text-only models give a clear message |
| Full installation with a model download | Passed with Llama 3.2 3B, Phi-4 mini and Mistral 7B |
| Word, Excel, UTF-16 and damaged attachments | Passed |
| macOS: start time | 0.4 to 3.7 s to the window |
| macOS: model download and answers | Passed with Gemma 3 1B and Phi-4 mini |
| macOS: update and exit | The new version replaces the old one, nothing keeps running after exit |
| macOS and Linux version: forged logins, foreign paths, oversized requests | No access gained |
| Start time, memory | 0.5 s to the window (1.2 s the first time), 131 MB |
| Installation, update, relocation, removal | Passed |
| Installer pages in English and Russian | Passed |
| External connections during an ordinary conversation | None |

**Not covered:** translations have not been reviewed by native speakers; other computers, Windows 10, AMD and Intel graphics cards, Macs with 8 GB of memory or an Intel processor, physical Linux machines.
