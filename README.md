# LILO — Local Intelligent LLM Orchestrator for Bioinformatics

**LILO** is a **bioinformatics orchestrator** that runs on your own computer and **executes real biological data analyses end-to-end in Python and R** — built for **molecular biologists, bioinformaticians, biochemists, and geneticists**.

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

It downloads the verified package, checks its SHA-256 hash, and opens the setup window. There:

1. If any item shows up as `[XX]`, click **Instalar o que falta** (install what is missing).
2. Tick the licence and click **Instalar tudo** (install everything).
3. When the console prints **LILO PRONTO**, the chat opens in your browser (`http://127.0.0.1:3000`).

The installer detects your CPU, RAM, and GPU, selects models that fit your hardware, and shows download sizes upfront (plan 20–60 GB of disk space; an NVIDIA GPU speeds up local execution significantly).

> The installer's own interface is in Portuguese. The labels you need are quoted above.

---

## Local or Cloud Engines (Your Choice — Nothing Extra to Install)

LILO runs **100% locally and free** using **Ollama** (select **`LILO`** in the model picker, or set `LILO_DEFAULT_MODEL=lilo:latest` in `.env`) — ideal for unpublished or sensitive biological datasets.

When you want frontier-class planning for complex multi-step Python/R bioinformatics pipelines, you can optionally enable cloud orchestrators by adding an API key to `%USERPROFILE%\LILO\app\.env` and running `lilo up` (**no extra software installation required**):

| Provider | `.env` key | Presets unlocked |
|---|---|---|
| **Local (free, offline)** | *(none)* | **LILO**, **LILO Pesquisa**, **LILO Desktop**, **LILO Code** |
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
| `lilo gpu-livre` / `lilo gpu-ok` | Frees VRAM for MD / Boltz / PyTorch jobs and restores LILO afterward |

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
