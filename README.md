<!--
  Medical Transcriber PT — README
  Created by Redfox using Claude
-->

<div align="center">

<img src="Assets/banner.svg" width="100%" alt="Medical Transcriber PT" />

<br />

[![CI](https://img.shields.io/github/actions/workflow/status/RafaDevpt/medical-transcriber-pt/ci.yml?branch=main&style=flat-square&label=CI&labelColor=0b1220)](https://github.com/RafaDevpt/medical-transcriber-pt/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/RafaDevpt/medical-transcriber-pt?style=flat-square&label=release&color=34d399&labelColor=0b1220)](https://github.com/RafaDevpt/medical-transcriber-pt/releases/latest)
![status](https://img.shields.io/badge/status-rebuild_in_progress-f59e0b?style=flat-square&labelColor=0b1220)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&labelColor=0b1220&logo=python&logoColor=white)
![offline](https://img.shields.io/badge/offline-100%-6E5494?style=flat-square&labelColor=0b1220)
![language](https://img.shields.io/badge/language-PT--PT-006600?style=flat-square&labelColor=0b1220)
![platforms](https://img.shields.io/badge/platforms-Windows_·_Linux_·_macOS-0078D6?style=flat-square&labelColor=0b1220)
![licence](https://img.shields.io/badge/licence-GPL--3.0-f59e0b?style=flat-square&labelColor=0b1220)

<br /><br />

<a href="https://github.com/RafaDevpt/Personal-AI-Projects"><img src="https://img.shields.io/badge/←_back_to_the_index-30363d?style=for-the-badge" /></a>
<a href="https://github.com/RafaDevpt/medical-transcriber-pt/releases/latest"><img src="https://img.shields.io/badge/download_the_latest_release_→-34d399?style=for-the-badge&labelColor=0b1220" /></a>

<sub>Part of <a href="https://github.com/RafaDevpt/Personal-AI-Projects"><b>Personal AI Projects</b></a> by Redfox</sub>

</div>

# 🎙️ Medical Transcriber PT

> **Offline medical audio transcription in European Portuguese**

> ⚠️ **Rebuilt from scratch.** The original v3 ("Premium", December 2025) was lost — this is a clean reimplementation with a modern interface and lighter local models.

---

## What it does

Transcribes spoken medical audio into text, **in European Portuguese**, running entirely on the local machine.

Generic transcription tools handle PT-BR far better than PT-PT, and medical vocabulary — drug names, anatomical terms, abbreviations — is exactly where they fall apart. This is built around both constraints.

- 🎧 Transcribes audio files to text
- 🇵🇹 Tuned for **European Portuguese**, not Brazilian
- 🔒 Runs **fully offline** with local models
- ✏️ Built-in **correction tool** for fixing the output without leaving the app
- 📄 Exports to **`.txt`**

---

## 🔒 Privacy

**Medical audio is special-category personal data under GDPR.** That single fact drove every architectural decision here.

- No cloud service, no API call, no telemetry — **audio never leaves the machine**
- Models run locally; there is no account and no upload step
- Transcriptions are written where the user chooses, nowhere else

Anyone using it with real recordings remains responsible for lawful basis, consent, storage and retention. The tool keeps the data local; the obligations stay with the user.

---

## Three independent versions

Each operating system gets its own complete copy of the application — its own `src/`, its own tests, its own launcher, its own requirements:

| Folder | System | Open with |
| :--- | :--- | :--- |
| `Windows/` | Windows 10 / 11 | double-click `EXECUTAR.bat` |
| `Linux/` | Any distribution | `./executar.sh` |
| `macOS/` | Apple Silicon and Intel | double-click `executar.command` |

They are **not** three copies of the same file. Each carries its own `platform_support.py`, and none of them contains a single operating-system branch — a test in each version fails if somebody adds one. The Windows one is the shortest, because there only FFmpeg needs installing. The Linux one is the longest, because it is the only system where nothing can be assumed: it reads `/etc/os-release` to choose between `apt`, `dnf`, `pacman`, `zypper` and `apk`, and detects Wayland versus X11 and PipeWire versus ALSA. The macOS one handles the system Python, Homebrew's two prefixes, and the microphone permission.

CI tests all three on their native runners — `windows-latest`, `ubuntu-latest`, `macos-latest`. A Linux version tested on a Windows runner proves nothing about what it does on Linux.

The cost, stated up front: **a fix to the transcription engine has to be applied three times.** That is the price of three independent versions rather than one with branches, and `CONTRIBUTING.md` explains how to keep them aligned.

---

## Requirements

| | |
| :--- | :--- |
| **OS** | Windows 10/11, Linux, macOS — **three independent versions**, one per system, in `Windows/`, `Linux/` and `macOS/`. Each user takes only the one for their system |
| **Python** | 3.11 or newer |
| **RAM** | 8 GB minimum, 16 GB recommended |
| **Disk** | Space for the local model files |
| **GPU** | Optional — CPU works, GPU is faster |
| **Not from pip** | FFmpeg (required), Tkinter (GUI), PortAudio (dictation) — on Windows only FFmpeg. Run `--diagnostico` and it names the exact command for the machine, down to the right package manager for the distribution |

---

## Installation

```bash
git clone --branch medical-transcriber --single-branch https://github.com/RafaDevpt/Personal-AI-Projects.git
cd Personal-AI-Projects
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

The model is downloaded once on first run and cached locally. After that, the application never needs a network connection.

---

## Usage

```bash
python main.py
```

1. Load an audio file
2. Transcribe
3. Review and fix in the correction pane
4. Export to `.txt`

---

## Design notes

<details>
<summary><b>Why lighter local models</b></summary>

<br />

The previous version leaned on heavier models that were slow to load and demanding to run. The rebuild prioritises models that are small enough to start quickly and run comfortably on a normal workstation, accepting a modest accuracy trade-off — the correction tool exists precisely because no model gets medical Portuguese perfect on the first pass.

</details>

<details>
<summary><b>Correction inside the app</b></summary>

<br />

Transcribe-then-fix-elsewhere means two tools and a copy-paste step. The correction pane keeps audio, transcript and edits in one place, so a term corrected once can be applied throughout.

</details>

<details>
<summary><b>Bilingual code comments</b></summary>

<br />

The source is documented in **PT-PT and EN-UK**. Portuguese for the domain terminology where the English equivalent would be a poor fit, English for the technical layer.

</details>

---

## Roadmap

- [ ] Speaker diarisation
- [ ] Custom medical vocabulary / term dictionary
- [ ] Live microphone transcription
- [ ] Export to `.docx` and `.pdf`
- [ ] Batch processing of multiple files
- [ ] Timestamped output

---

## Disclaimer

This is a personal transcription tool. It is **not a medical device**, produces no clinical interpretation, and its output must be reviewed by a qualified person before any use that matters.

---

## Licence

GPL-3.0 — see [`LICENSE`](LICENSE) in the repository root.

<div align="center">
<sub>Created by Redfox using Claude</sub>
</div>


## 🐳 Docker & Terraform

The graphical interface stays a desktop app: a container has no screen. Docker runs the command line, which is the part worth automating.

Files: [`Transcritor-Medico-PT/Linux/Dockerfile`](Transcritor-Medico-PT/Linux/Dockerfile) · [`Transcritor-Medico-PT/Linux/terraform/`](Transcritor-Medico-PT/Linux/terraform/)

### Docker

```bash
cd Transcritor-Medico-PT/Linux
docker build -t local/transcritor-medico .
docker run --rm local/transcritor-medico --help
```

Everything the app reads or writes lives in `/dados`; a host folder is mounted there and the container runs as the invoking user (`--user`), so the files it writes belong to that user.

Transcribe every file in ./audio:

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/dados" local/transcritor-medico --batch --audio-dir audio --output-dir transcricoes --model small
```

The first run downloads the model, so it needs network; it is kept in `.cache/` inside the mounted folder, and later runs can use `--network none`.

### Terraform

Builds the image and creates a container with the same hardening (read-only filesystem, no capabilities, unprivileged user).

```bash
cd Transcritor-Medico-PT/Linux/terraform
mkdir -p dados
terraform init
terraform apply -var "pasta_dados=./dados" -var "utilizador=$(id -u):$(id -g)"
docker logs transcritor-medico            # output
docker start -a transcritor-medico        # run again with the same settings
terraform destroy
```

Change what it runs with `-var 'comando=[...]'` (default: `["--batch", "--audio-dir", "audio", "--output-dir", "transcricoes", "--model", "small"]`). Secrets go in `TF_VAR_ambiente`, never in the `.tf` files.
