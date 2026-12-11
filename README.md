# LILO v15.3 — Local Intelligent LLM Orchestrator for Bioinformatics

![Version](https://img.shields.io/badge/version-15.3-blue)
![Windows](https://img.shields.io/badge/Windows-64--bit%20Native%20.exe-0078D6)
![Ollama](https://img.shields.io/badge/Local%20LLM-Qwen3.5%20(32K)-76b900)
![Licence](https://img.shields.io/badge/licence-PolyForm%20Strict%201.0.0-orange)

**LILO** is a **bioinformatics orchestrator** that runs natively on Windows (`lilo-engine.exe`) and **executes real biological data analyses end-to-end in Python and R** — built for **molecular biologists, bioinformaticians, biochemists, and geneticists**.

Instead of pasting snippets back and forth from a generic web chatbot, you point LILO to your project folder (`+` → **`Anexar Pastas`**), and it profiles your biological files on disk, writes and runs reproducible **Python** and **R** scripts in your local environments, checks statistical assumptions, generates publication-ready tables and figures, queries biomedical databases, and preserves persistent project memory.

---

## Why researchers use LILO

| Field | What LILO executes directly on your machine |
|---|---|
| **Molecular Biology & Transcriptomics** | Profiles count/expression matrices (`CSV`, `TSV`, `Excel`, `Parquet`) and sequence files (`FASTA`, `FASTQ`, `GTF`, `BED`, `.gz`), runs differential expression and enrichment workflows in **R** (`DESeq2`, `limma`, `edgeR`) and **Python** (`pandas`, `scipy`, `statsmodels`), and cross-checks results against PubMed, Europe PMC, and bioRxiv. |
| **Genetics & Genomics** | Inspects variant call files (`VCF`/`VCF.gz`), filters loci and allele frequencies, runs multiple-testing corrections (Benjamini-Hochberg FDR) and non-parametric tests, and integrates gene–disease–drug evidence via **Open Targets**. |
| **Biochemistry & Structural Biology** | Profiles 3D coordinate files (`PDB`, `mmCIF`), analyzes bench and dose–response assays with built-in statistical checks (normality, Welch *t*-test, Mann-Whitney U, ANOVA/Tukey, Kruskal-Wallis — validated against R), and queries **ChEMBL** and **ClinicalTrials.gov**. |
| **Bioinformatics & Multi-omics** | Inspects single-cell and numerical matrices (`H5`, `H5AD`, `NPY`, `NPZ`), runs **Python**, **R**, **PowerShell**, and **WSL** pipelines across your local conda/mamba environments, launches long-running background jobs with **RAM (≤ 80%) and GPU guards**, and archives every executed script + output for full reproducibility. |

### What makes it different from a plain chatbot
- **3-Column Productive Workspace UI (new in v15.3):** integrates a clean 3-column workspace directly on top of Open WebUI — **Left Sidebar** (quick project switcher for `.project-memory/` with `active`/`frozen` badges and one-click `State`/`Tasks`/`Skills` shortcuts), **Center Lean Prompt Bar** (4 synced controls: **Engine**, **Thinking** `Auto/Fast/Deep`, **Action Mode** `Auto/Approve/Chat`, **`+ Folder`**, plus a clean-composer toggle), and a **Collapsible Resizable Right Sidecar (`Ctrl+Shift+L`)** featuring live **Hardware/RAM/GPU/VRAM/Ollama** telemetry (zero VRAM reload), **Background Jobs**, **Task Checklist**, an **Integrated Artifact Viewer** (PNG/SVG with lightbox zoom, filterable CSV/TSV tables, Markdown/code, and a **100% offline local 3D Canvas viewer** for `.pdb`/`.cif` structures), **Project Memory** with clickable cross-file links, and a **Skills Catalog**.
- **Standalone Windows Native Engine (`lilo-engine.exe`):** ships as a compiled native Windows x64 executable (`bin\lilo-engine\lilo-engine.exe`, zero exposed `.py` source files). Hardware profiling, preset setup, and the MCP host bridge run natively out of the box — your Conda/Miniforge and R installations are used strictly to execute your scientific analyses.
- **Next-Gen Qwen3.5 Local Models + Adaptive Thinking:** default local engine runs **Qwen3.5-9B** (`lilo:latest`, 32K context, native vision, ~6.2 GB VRAM — runs 100% on a 12 GB GPU) plus **LILO Cientista** (**Qwen3.5-35B-A3B** local MoE at 32K) and an automatic **Adaptive Thinking** filter (fast direct replies on simple questions, deep step-by-step reasoning on complex code/data analyses).
- **Native biological data profiling (`dados_perfil`):** automatically inspects `CSV/TSV/Excel/Parquet`, `FASTA/FASTQ`, `VCF`, `BED/GTF`, `H5/H5AD`, `PDB/mmCIF`, and `.gz` files — catching missing columns, duplicate IDs, and low-cardinality factors *before* running code.
- **Real Python & R execution on your host:** runs code directly against your local datasets (never uploading raw files when running locally), with automatic execution provenance (saved scripts + full `stdout`/`stderr` + reproducible delivery packages with SHA-256 manifests).
- **One-click project & Git context:** inside the chat, click **`+` → `Anexar Pastas`** to attach Windows folders (native Explorer picker) and GitHub repositories directly to the conversation.
- **Built-in literature & local PDF library:** searches your own PDF collection (hybrid semantic + full-text index) alongside live biomedical MCP connectors (PubMed, Europe PMC, bioRxiv, ChEMBL, ClinicalTrials.gov, Open Targets).
- **Persistent project memory & scientific skills:** reads and updates structured project memory (`.project-memory/`) so you can resume multi-week analyses without re-explaining context, and follows reusable scientific workflow guides (`SKILL.md`).
- **Safety by design:** built-in read/write root guards, secret protection (`.env`, keys, tokens are never readable), approval mode (`manual` = Allow/Deny per tool call), and automatic separation of web-browsing presets from code-execution presets.

---

## Install

Windows 10 or 11 (64-bit). Open **PowerShell**, paste this line and press Enter:

```powershell
irm https://github.com/luizdione/Platform_LILO_IA/releases/latest/download/instalar.ps1 | iex
```

It downloads the verified native Windows package (`LILO-15.3.0-win64-nativo.zip`), checks its SHA-256 hash, extracts `bin\lilo-engine\lilo-engine.exe`, and opens the setup window. There:

1. If any item shows up as `[XX]`, click **Instalar o que falta** (install what is missing).
2. Tick the licence and click **Instalar tudo** (install everything).
3. When the console prints **LILO PRONTO**, the chat opens in your browser (`http://127.0.0.1:3000`).

The installer detects your CPU, RAM, and GPU, calculates the optimal Qwen3.5 profile natively via `lilo-engine.exe`, and shows download sizes upfront (plan 15–60 GB of disk space; a 12 GB NVIDIA GPU runs `qwen3.5:9b` at 32K 100% on GPU).

> The installer's own interface is in Portuguese. The labels you need are quoted above.

---

## Local or Cloud Engines (Your Choice — Nothing Extra to Install)

LILO runs **100% locally and free** using **Ollama** (select **`LILO`** in the model picker, or set `LILO_DEFAULT_MODEL=lilo:latest` in `.env`) — ideal for unpublished or sensitive biological datasets.

When you want frontier-class planning for complex multi-step Python/R bioinformatics pipelines, you can optionally enable cloud orchestrators by adding an API key to `%USERPROFILE%\LILO\app\.env` and running `lilo up` (**no extra software installation required**):

| Provider | `.env` key | Presets unlocked |
|---|---|---|
| **Local (free, offline)** | *(none)* | **LILO** (`qwen3.5:9b` 32K), **LILO Cientista** (`qwen3.5:35b-a3b` 32K), **LILO Pesquisa**, **LILO Desktop**, **LILO Code** |
| **OpenRouter** *(optional)* | `OPENROUTER_API_KEY=sk-or-v1-...` | **LILO Orquestrador (Gemini)** (default) & **LILO Orquestrador (Ergo)** |
| **Google AI Studio** *(direct, no OpenRouter)* | `GEMINI_API_KEY=AIza...` | **LILO Orquestrador (Gemini direto)** |
| **Anthropic** *(optional)* | `ANTHROPIC_API_KEY=sk-ant-...` | **LILO Orquestrador (Claude)** & **LILO Pesquisa (Claude)** |

---

## Daily Use

| Command | What it does |
|---|---|
| `lilo` | Starts the bridge, literature gateway, and chat interface |
| `lilo status` | Shows GPU, models, interface, bridge, and gateway status |
| `lilo down` | Shuts everything down cleanly |
| `lilo gpu-livre` / `lilo gpu-ok` | Frees VRAM for PyTorch / GPU simulation jobs and restores LILO afterward |

Inside the chat, click **`+` → `Anexar Pastas`** to link project folders and GitHub repositories to the current conversation, toggle **Intérprete de Código**, or switch **Modo de agir** (`automatico`, `manual` with Allow/Deny per step, `plano`).

Full walkthrough, API setup, removal, and troubleshooting: [INSTALL.md](INSTALL.md).

---

## Privacy

Your datasets, scripts, conversations, and project memory stay on your own computer. Nothing leaves your machine unless you explicitly select a cloud orchestrator (OpenRouter / Google AI Studio / Anthropic) or ask a literature/database tool (e.g. PubMed, ChEMBL, Open Targets) for external records.

## Licence

**PolyForm Strict 1.0.0** ([LICENSE](LICENSE)): free, non-commercial use (academic research, teaching, personal use, non-profit and public institutions), with no redistribution and no modification. For any other use, open an *issue*. Ollama, Open WebUI, OpenCode, and Docker Desktop carry their own licences and are not redistributed here.

Required Notice: Copyright Luiz Dione Barbosa De-Melo (https://github.com/luizdione/Platform_LILO_IA)

## Help & Feedback

Open an [*issue*](https://github.com/luizdione/Platform_LILO_IA/issues).
