# LILO

An AI research assistant that runs on your own computer. You chat with it in your browser, and it reads PDFs,
runs statistics, executes code and keeps the memory of your projects.

## Install

Windows 10 or 11. Open **PowerShell**, paste this line and press Enter:

```powershell
irm https://github.com/luizdione/Platform_LILO_IA/releases/latest/download/instalar.ps1 | iex
```

It downloads the installer, verifies the file and opens a window. There:

1. If any item shows up as `[XX]`, click **Instalar o que falta** (install what is missing).
2. Tick the licence and click **Instalar tudo** (install everything).
3. When the console prints **LILO PRONTO**, the chat opens in your browser.

The installer picks the models that fit your machine and shows their size before downloading. Set aside 20 to
60 GB of disk space. With an NVIDIA card, answers come much faster.

> The installer's own interface is in Portuguese. The labels you need are quoted above.

## Cloud orchestrators (OpenRouter — optional, no installation needed)

LILO runs **100% locally and free** using Ollama (select **`LILO`** in the model picker, or set
`LILO_DEFAULT_MODEL=lilo:latest` in `.env`).

From **v15.0.0** onward, the default chat preset is **LILO Orquestrador (Gemini)** (Gemini 3.8 Flash, 1M context,
multimodal, with **Amazon Ergo 1.0** also available in the picker), powered via **OpenRouter**. You do **not**
need to install OpenRouter — just add an API key:

1. Create an API key at https://openrouter.ai/keys (`sk-or-v1-...`).
2. Add `OPENROUTER_API_KEY=sk-or-v1-...` to `%USERPROFILE%\LILO\app\.env`.
3. Run `lilo up` so the interface loads your key.

*(Optional: add `ANTHROPIC_API_KEY=...` in the same `.env` file to enable the Claude presets.)*

## Use

| Command | What it does |
|---|---|
| `lilo` | Starts it and opens the chat |
| `lilo status` | Shows what is running |
| `lilo down` | Shuts it down |

Inside the chat, click **`+` → `Anexar Pastas`** to pick Windows folders (Explorer) and GitHub repositories for
the current conversation.

Full walkthrough, OpenRouter setup, removal and common problems: [INSTALL.md](INSTALL.md).

## Privacy

Conversations and files stay on your computer. Nothing leaves it unless you choose a cloud orchestrator
(OpenRouter / Anthropic) or ask an external service for something, such as a literature search.

## Licence

**PolyForm Strict 1.0.0** ([LICENSE](LICENSE)): free, non-commercial use, with no redistribution and no
modification. For any other use, open an *issue*. Ollama, Open WebUI and Docker Desktop have their own
licences and are not redistributed here.

Required Notice: Copyright Luiz Dione Barbosa De-Melo (https://github.com/luizdione/Platform_LILO_IA)

## Help

Open an [*issue*](https://github.com/luizdione/Platform_LILO_IA/issues).
