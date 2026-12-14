<div align="center">

# 🪐 OrbitCode 🚀

**An AI coding agent for your terminal.**
Use free cloud models, or run fully local with Ollama.

💻 Windows & Linux · ⌨️ Terminal UI · 🆓 Free · 🏠 Local or ☁️ Cloud

</div>

> [!TIP]
> **After installing, open a terminal and type `orbitcode` to start.**

---

## What is OrbitCode?

OrbitCode is an AI coding agent that lives in your terminal. You open it inside a project folder, tell it what you want in plain words, and it reads your code, edits files, runs commands and explains what it's doing.

It works two ways:

- **Cloud:** use the free online models included, with nothing to set up.
- **Local:** connect it to [Ollama](https://ollama.com) and run an AI model on your own PC. Private, offline, no API keys and no usage limits.

## Features

- 🤖 **A real coding agent:** reads, creates and edits files, runs terminal commands and searches the web.
- 🏠 **Runs locally with Ollama:** your code never leaves your computer.
- ☁️ **Free cloud models** included, if you don't want to run a model yourself.
- 🔀 **Two built-in agents:** **Build** for making changes and **Plan** for read-only analysis. Switch between them with `Shift+Tab`.
- 🔐 **Asks before acting:** OrbitCode asks your permission before risky actions like editing files or running commands.
- 🎨 **A clean space-themed terminal interface** with sessions, tabs and a command palette (`Ctrl+P`).
- ⚡ **One-click installer:** no admin rights needed.

## Requirements

| | Minimum |
|---|---|
| **System** | Windows 10 or 11 (64-bit), or Linux (64-bit, x86-64) |
| **Disk** | About 300 MB for OrbitCode, plus 5–20 GB per local model |
| **Internet** | Needed for cloud models. Not needed for local models. |
| **For local models** | [Ollama](https://ollama.com) and ideally a graphics card with 8 GB or more (see [Choosing a local model](#choosing-a-local-model)) |

## Installation

> [!WARNING]
> **Only download OrbitCode from this GitHub page.** Copies from other websites may be modified and contain viruses.

Go to [**Releases**](../../releases) and download the file for your system:

| System | Download |
|---|---|
| Windows | `OrbitCode-windows-x64.zip` |
| Linux | `OrbitCode-linux-x64.tar.gz` |

### Windows

1. Extract `OrbitCode-windows-x64.zip` anywhere.
2. Double-click **`Install OrbitCode.cmd`**.
3. Open a **new** terminal window (PowerShell, Command Prompt or Windows Terminal).
4. Check that it worked:
   ```
   orbitcode --version
   ```

The installer copies OrbitCode to `%LOCALAPPDATA%\Programs\OrbitCode` and adds it to your PATH. It doesn't need administrator rights.

**To start OrbitCode,** open a terminal and type `orbitcode`.

### Linux

1. Extract the download and run the installer:
   ```
   tar -xzf OrbitCode-linux-x64.tar.gz
   cd OrbitCode-linux-x64
   ./install.sh
   ```
2. Open a **new** terminal.
3. Check that it worked:
   ```
   orbitcode --version
   ```

The installer copies OrbitCode to `~/.local/bin` and adds it to your PATH. It doesn't need `sudo`.

**To start OrbitCode,** open a terminal and type `orbitcode`.

### Verify your download (optional)

Every release lists a **SHA-256 checksum** for each file. If the checksum of your download matches the one on the release page, the file is the original and hasn't been modified.

- **Windows (PowerShell):**
  ```
  Get-FileHash OrbitCode-windows-x64.zip
  ```
- **Linux:**
  ```
  sha256sum OrbitCode-linux-x64.tar.gz
  ```

### What's in the download

| Windows | Linux | What it does |
|---|---|---|
| `orbitcode.exe` | `orbitcode` | OrbitCode itself |
| `Install OrbitCode.cmd` | `install.sh` | Installs OrbitCode and adds it to your PATH |
| `Uninstall OrbitCode.cmd` | `install.sh --uninstall` | Removes OrbitCode and takes it off your PATH |
| `install-orbitcode.ps1` | | The script the two `.cmd` files run |
| `THIRD-PARTY-NOTICES.txt` | `THIRD-PARTY-NOTICES.txt` | Licenses of third-party components |

## Quick start

1. Open a terminal **inside your project folder**:
   ```
   cd path/to/your/project
   ```
2. Start OrbitCode by typing:
   ```
   orbitcode
   ```
   That's the only command you need. OrbitCode opens right in your terminal.
3. Choose a model: press `Ctrl+P` and search for **model**.
4. Type what you want, for example:
   > Explain what this project does.

   > Add a button that saves the file in app.js.

   > Find and fix the error when I run main.py.

## Using local models (Ollama)

1. Install **Ollama** from [ollama.com](https://ollama.com) and open it.
2. Download a model. For an 8 GB graphics card:
   ```
   ollama pull qwen3.5:9b
   ```
3. Give the model a bigger memory (context window), so it remembers the whole conversation:
   - **Windows:** run `setx OLLAMA_CONTEXT_LENGTH 16384` in PowerShell, then quit Ollama (right-click its icon by the clock → Quit) and open it again.
   - **Linux:** run `sudo systemctl edit ollama`, add these two lines, save, then run `sudo systemctl restart ollama`:
     ```
     [Service]
     Environment="OLLAMA_CONTEXT_LENGTH=16384"
     ```
4. In OrbitCode, press `Ctrl+P`, search for **model** and choose the model you downloaded.

OrbitCode finds your Ollama models automatically.

### Choosing a local model

Speed depends on your **graphics card memory (VRAM)**, not your disk space. The model should fit fully in your graphics card.

| Graphics card memory | Recommended model | Command |
|---|---|---|
| Less than 8 GB | Use the free cloud models | — |
| 8 GB | Qwen3.5 9B | `ollama pull qwen3.5:9b` |
| 16 GB | gpt-oss 20B | `ollama pull gpt-oss:20b` |
| 24 GB or more | Qwen3-Coder 30B | `ollama pull qwen3-coder:30b` |

To check your graphics card memory: on Windows, **Task Manager → Performance → GPU → Dedicated GPU memory**. On Linux with an NVIDIA card, run `nvidia-smi`.

## Commands

| Command | What it does |
|---|---|
| `orbitcode` | Starts OrbitCode in the current folder |
| `orbitcode path/to/project` | Starts OrbitCode in a specific folder |
| `orbitcode --continue` | Continues your last session |
| `orbitcode run "your message"` | Runs one message without opening the interface |
| `orbitcode models` | Lists available models |
| `orbitcode service stop` | Stops OrbitCode's background server |
| `orbitcode --version` | Shows the installed version |
| `orbitcode --help` | Shows all commands |

### Inside OrbitCode

| Key | Action |
|---|---|
| `Ctrl+P` | Open the command palette (models, themes, sessions and more) |
| `Shift+Tab` | Switch between the **Build** and **Plan** agents |

## Safety

OrbitCode can edit files, delete files and run commands on your computer, and AI models can make mistakes. To stay safe:

- **Read each permission request** before approving it.
- **Don't use `--auto`**, which approves actions automatically.
- **Open OrbitCode only inside your project folder**, not your whole drive or user folder.
- **Keep backups** of your projects, or use Git so you can undo any change.

## Troubleshooting

**The AI takes a long time to answer.**
The model probably doesn't fit in your graphics card. While it's answering, run `ollama ps` in another terminal. If the PROCESSOR column doesn't say `100% GPU`, use a smaller model from the [table above](#choosing-a-local-model). The first message of each session is always the slowest.

**The AI forgets what it said earlier.**
Its memory (context window) is too small. Set `OLLAMA_CONTEXT_LENGTH` as shown in [Using local models](#using-local-models-ollama), restart Ollama, and start a new session.

**`orbitcode` isn't recognized as a command.**
Open a **new** terminal after installing. If it still doesn't work, run the installer again.

**The installer or update says the file is in use.**
OrbitCode keeps a background server running. Close OrbitCode, run `orbitcode service stop`, and try again. The installer also tries to do this for you.

**The AI writes code in the chat instead of editing the file.**
Some smaller models are weaker at using tools. Try one of the recommended models, or ask it directly to edit the file.

## Uninstalling

On Windows, double-click **`Uninstall OrbitCode.cmd`**. On Linux, run `./install.sh --uninstall`. Both remove OrbitCode **completely**: the program, its PATH entry, and all its settings, sessions, chat history and saved logins. They ask for confirmation first, because this can't be undone. Ollama and your models stay installed; remove them with `ollama rm model-name` if you want.

## FAQ

**Is OrbitCode free?**
Yes. The free cloud models and local models through Ollama cost nothing.

**I found OrbitCode on another website. Is it safe?**
Not necessarily. The only official place to download OrbitCode is this GitHub page. If you got it somewhere else, delete it and download it again from [Releases](../../releases).

**Does my code get sent anywhere?**
With local models, no: everything runs on your computer. With cloud models, your messages are sent to that model's provider.

**Does it work on Mac?**
Not yet. OrbitCode is available for Windows and Linux (64-bit) for now.

**Is OrbitCode open source?**
No. OrbitCode is closed source.

---

<div align="center">

© 2026 OrbitCode. All rights reserved.

</div>
