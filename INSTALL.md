# Installing LILO

## Step by step

1. Open **PowerShell**: Start menu, type `PowerShell`, press Enter. It does not need to run as administrator.
2. Paste this line and press Enter:

   ```powershell
   irm https://github.com/luizdione/Platform_LILO_IA/releases/latest/download/instalar.ps1 | iex
   ```

3. In the installer window, if any item shows up as `[XX]`, click **Instalar o que falta** (install what is
   missing) and accept each program's terms. Docker Desktop may ask you to restart Windows and to be opened
   once. Then click **Verificar** (check again).
4. Review the profile it calculated, tick the licence and click **Instalar tudo** (install everything).
5. When the console prints **LILO PRONTO**, your browser opens at http://127.0.0.1:3000.

> The installer's interface is in Portuguese. The buttons you need are quoted above.

If the console is interrupted, run the installer again: the steps already done go by quickly, and Ollama
resumes the download.

**About that line:** `irm` downloads the script and `iex` runs it. It fetches the latest native Windows release package
(`LILO-*-win64-nativo.zip`, including the compiled `bin\lilo-engine\lilo-engine.exe` binary), verifies its SHA-256 hash,
extracts it to `%USERPROFILE%\LILO\app`, and opens the setup window. Programs and models are only installed from that
window, with your click. Hardware profiling and the MCP host bridge run natively inside `lilo-engine.exe`; Miniforge/Conda
is used only for running your scientific Python/R analysis scripts.

**Rather read it first?** Download the script, open it and then run it:

```powershell
irm https://github.com/luizdione/Platform_LILO_IA/releases/latest/download/instalar.ps1 -OutFile instalar.ps1
notepad instalar.ps1
powershell -ExecutionPolicy Bypass -File instalar.ps1
```

**Without that line:** download the zip from *Releases*, extract it outside any synchronised folder and
double-click `Instalar-LILO.bat`.

## Cloud orchestrators (OpenRouter — optional)

**You do not need to install OpenRouter.** OpenRouter is a cloud API gateway; LILO connects to it directly when
an API key is configured.

Starting with **v15.0.0**, the default preset when opening LILO is **LILO Orquestrador (Gemini)** (Gemini 3.8
Flash via OpenRouter, with **Amazon Ergo 1.0** also available in the model picker). To enable both presets:

1. Create an account and generate an API key at https://openrouter.ai/keys (starts with `sk-or-v1-`).
2. Open `%USERPROFILE%\LILO\app\.env` in Notepad and add:

   ```ini
   OPENROUTER_API_KEY=sk-or-v1-your-key-here
   ```

3. Run `lilo up` in PowerShell so the container restarts with the key loaded.

**Want 100% local, zero-cost operation without any cloud key?**
- Pick **`LILO`** in the top model selector (runs locally via Ollama), or
- Add `LILO_DEFAULT_MODEL=lilo:latest` to `%USERPROFILE%\LILO\app\.env` and run `lilo up` so the local model opens
  by default.

*(Optional: you can also add `ANTHROPIC_API_KEY=...` to `.env` to enable the Claude Sonnet presets.)*

## Commands

In any new terminal:

| Command | What it does |
|---|---|
| `lilo` | Starts whatever is stopped and opens the chat |
| `lilo down` | Shuts it down and unloads the model from memory |
| `lilo status` | Shows what is running |
| `lilo bench` | Measures the speed on your machine |
| `lilo gpu-livre` | Releases the graphics card for another program |
| `lilo gpu-ok` | Gives the card back to LILO |
| `lilo instalar` | Reopens the installer, to change model or card |

## Requirements

- Windows 10 or 11, 64-bit (standalone native `lilo-engine.exe` included).
- Miniforge (for running your Python/R scripts), Docker Desktop with WSL 2, and Ollama: the **Instalar o que falta** button takes care of them.
- An NVIDIA card with a recent driver is recommended (e.g., 12 GB VRAM runs `qwen3.5:9b` at 32K 100% on GPU); without one LILO runs slower on CPU.
- 15 to 60 GB of free space, depending on the models. The installer shows the total before downloading.

Docker Desktop has its own terms and requires a subscription in larger organisations. Check them as you accept.

## Updating and removing

**Updating:** run the install line again. Your `.env` (including API keys) and conversations are kept. After
updating from an older version, run `lilo perfil aplicar`, `lilo up` and `lilo presets`.

**Removing:**

1. `lilo down`
2. `docker compose -f "$env:USERPROFILE\LILO\app\compose.yaml" down -v` (deletes the conversations, with no
   way back)
3. `ollama rm lilo lilo-code`, and the base models listed by `ollama list`
4. `conda env remove -n lilo`
5. Delete `%USERPROFILE%\LILO`, `%LOCALAPPDATA%\LILO` and the shortcut, and remove
   `%LOCALAPPDATA%\LILO\bin` from your user PATH

## Common problems

- **`lilo` is not recognised:** open a new terminal.
- **The line does not run:** make sure you are in PowerShell, not in Command Prompt.
- **Docker is stopped:** open Docker Desktop and click **Verificar**.
- **Docker complains about WSL or virtualisation:** in PowerShell as administrator, run `wsl --install` and
  restart. If it persists, enable virtualisation in the BIOS.
- **Ollama does not answer:** open the Ollama app and click **Verificar**.
- **Slow answers:** run `lilo instalar` and pick a smaller model.
- **"GPU reservada" (card reserved):** run `lilo gpu-ok`.

**Help:** open an *issue* at https://github.com/luizdione/Platform_LILO_IA/issues. If you attach
`%LOCALAPPDATA%\LILO\instalacao.log`, check it first: it carries your user and computer names.

## Licence

**PolyForm Strict 1.0.0:** non-commercial use, with no redistribution and no modification. Full text in
`LICENSE`.
