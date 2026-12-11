<div align="center">

```
         ▄    ▀ ▄                ▄
█▀▀█ █▀▀ █▀▀█ █ █▀▀  █▀▀▀ █▀▀█ █▀▀█ █▀▀█
█  █ █   █  █ █ █    █    █  █ █  █ █▀▀▀
▀▀▀▀ ▀   ▀▀▀▀ ▀ ▀▀▀  ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀
```

**An AI coding agent for your terminal.**
Use free cloud models, or run fully local with Ollama.

🪐 Windows · Terminal UI · Free · Local or cloud

</div>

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
| **System** | Windows 10 or 11 (64-bit) |
| **Disk** | About 300 MB for OrbitCode, plus 5–20 GB per local model |
| **Internet** | Needed for cloud models. Not needed for local models. |
| **For local models** | [Ollama](https://ollama.com) and ideally a graphics card with 8 GB or more (see [Choosing a local model](#choosing-a-local-model)) |

## Installation

1. Go to [**Releases**](../../releases) and download the latest `OrbitCode-vX.X.X-windows-x64.zip`.
2. Extract the zip anywhere.
3. Double-click **`Install OrbitCode.cmd`**.
4. Open a **new** terminal window (PowerShell, Command Prompt or Windows Terminal).
5. Check that it worked:
   ```
   orbitcode --version
   ```

The installer copies OrbitCode to `%LOCALAPPDATA%\Programs\OrbitCode` and adds it to your PATH. It doesn't need administrator rights.

### What's in the zip

| File | What it does |
|---|---|
| `orbitcode.exe` | OrbitCode itself |
| `Install OrbitCode.cmd` | Installs OrbitCode and adds it to your PATH |
| `Uninstall OrbitCode.cmd` | Removes OrbitCode and takes it off your PATH |
| `install-orbitcode.ps1` | The script the two `.cmd` files run |
| `Modelfile` | Settings for the recommended local model |
| `Create OrbitCode Model.cmd` | Creates the `orbitcode` model in Ollama |
| `THIRD-PARTY-NOTICES.txt` | Licenses of the open-source software inside OrbitCode |

## Quick start

1. Open a terminal **inside your project folder**:
   ```
   cd C:\path\to\your\project
   ```
2. Start OrbitCode:
   ```
   orbitcode
   ```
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
3. Double-click **`Create OrbitCode Model.cmd`** from the zip. This creates a model called `orbitcode`, with a bigger memory (context window) so it remembers the whole conversation.
4. In OrbitCode, choose the **`orbitcode`** model.

OrbitCode finds your Ollama models automatically. You can also choose any other model you've downloaded.

### Choosing a local model

Speed depends on your **graphics card memory (VRAM)**, not your disk space. The model should fit fully in your graphics card.

| Graphics card memory | Recommended model | Command |
|---|---|---|
| Less than 8 GB | Use the free cloud models | — |
| 8 GB | Qwen3.5 9B | `ollama pull qwen3.5:9b` |
| 16 GB | gpt-oss 20B | `ollama pull gpt-oss:20b` |
| 24 GB or more | Qwen3-Coder 30B | `ollama pull qwen3-coder:30b` |

To check your graphics card memory: **Task Manager → Performance → GPU → Dedicated GPU memory**.

If you use a different model with `Create OrbitCode Model.cmd`, open `Modelfile` in Notepad, change the `FROM` line to that model, save, and run the `.cmd` again.

## Commands

| Command | What it does |
|---|---|
| `orbitcode` | Starts OrbitCode in the current folder |
| `orbitcode C:\path\to\project` | Starts OrbitCode in a specific folder |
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
Its memory (context window) is too small. Use the `orbitcode` model made with `Create OrbitCode Model.cmd`, and start a new session.

**`orbitcode` isn't recognized as a command.**
Open a **new** terminal after installing. If it still doesn't work, run `Install OrbitCode.cmd` again.

**The installer or update says the file is in use.**
OrbitCode keeps a background server running. Close OrbitCode, run `orbitcode service stop`, and try again.

**The AI writes code in the chat instead of editing the file.**
Some smaller models are weaker at using tools. Try one of the recommended models, or ask it directly to edit the file.

## Uninstalling

Double-click **`Uninstall OrbitCode.cmd`**. It removes OrbitCode and takes it off your PATH. Your Ollama models stay installed; remove them with `ollama rm model-name` if you want.

## FAQ

**Is OrbitCode free?**
Yes. The free cloud models and local models through Ollama cost nothing.

**Does my code get sent anywhere?**
With local models, no: everything runs on your computer. With cloud models, your messages are sent to that model's provider.

**Does it work on Mac or Linux?**
Not yet. OrbitCode is Windows-only for now.

**Is OrbitCode open source?**
No. OrbitCode is closed source. It's built on open-source software, listed in `THIRD-PARTY-NOTICES.txt`.

## Credits

OrbitCode is built on [OpenCode](https://github.com/anomalyco/opencode), which is licensed under the MIT License. OrbitCode is not affiliated with or endorsed by OpenCode. The licenses of OpenCode and the other open-source components are included in `THIRD-PARTY-NOTICES.txt`.

---

<div align="center">

© 2026 OrbitCode. All rights reserved.

</div>
