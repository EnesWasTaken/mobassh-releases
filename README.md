<p align="center">
  <a href="https://github.com/EnesWasTaken/mobassh-releases/releases/latest"><img src="assets/hero.gif" width="100%" alt="MobaSSH: SSH, files and terminals for Windows"></a>
</p>

<p align="center">
  <a href="https://github.com/EnesWasTaken/mobassh-releases/releases/latest"><img alt="Download the latest version" src="https://img.shields.io/github/v/release/EnesWasTaken/mobassh-releases?style=for-the-badge&label=download&color=3d8bfd"></a>
  <img alt="Windows 10, 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge">
  <img alt="Rust" src="https://img.shields.io/badge/made%20with-Rust-c46a3a?style=for-the-badge">
  <img alt="downloads" src="https://img.shields.io/github/downloads/EnesWasTaken/mobassh-releases/total?style=for-the-badge&label=downloads&color=2f9e62">
</p>

<p align="center"><b>English</b> · <a href="README.tr.md">Türkçe</a></p>

<p align="center">
  One window for your servers: terminal, file transfer, remote desktop, port forwards<br>
  and an assistant that explains errors. Written in Rust, starts in a moment.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#ai-assistant">AI assistant</a> ·
  <a href="#companions">Companions</a> ·
  <a href="#is-it-safe">Safety</a>
</p>

<p align="center"><img src="assets/terminal.gif" width="92%" alt="A deployment in the MobaSSH terminal while a pixel art companion types along"></p>

## Install

1. Download **`MobaSSH-Setup-….exe`** from the [latest release](https://github.com/EnesWasTaken/mobassh-releases/releases/latest).
2. Run it. It installs for your user only and needs no administrator rights.
3. Open MobaSSH. A short tour shows you how to add your first server.

Prefer no installer? **`mobassh.exe`** on the same page is the whole program in one file.

> [!NOTE]
> The files are not code-signed yet, so Windows may say *"Windows protected your PC"*.
> [Check the file](#is-it-safe) first, then choose **More info → Run anyway**.

## What's new

<p align="center"><a href="https://github.com/EnesWasTaken/mobassh-releases/releases/tag/v1.1.0"><img src="assets/whats-new-1.1.svg" width="100%" alt="MobaSSH 1.1: six languages, saved commands, sign-in without a password and alerts"></a></p>

- **Six languages**: English, Türkçe, Deutsch, Español, Français and Русский
- **Saved commands** with blanks to fill in, for one server or several
- **Sign in without a password**: MobaSSH makes the SSH key and sets it up on your server
- **Alerts** for a disk that fills up, a lost server and a long command that is done
- **Automatic reconnect**, a rebuilt Task Manager, and a new look from the start page to the settings

<p align="center"><img src="assets/tour.gif" width="80%" alt="The tour of MobaSSH 1.1 in six languages"></p>

## Features

| | |
| :-- | :-- |
| **Terminals** | SSH, Telnet, PowerShell, Command Prompt and WSL in tabs, side by side, or typed into all at once with MultiExec |
| **Files** | An SFTP browser next to every SSH session. It follows the terminal's folder; drag files in and out |
| **Editor** | Open a file on the server, press <kbd>Ctrl</kbd> <kbd>S</kbd>, and it is saved back |
| **Remote desktop** | RDP and VNC in the same window |
| **Port forwards** | Open a server's port on your PC, or a port of your PC on the server. They reconnect by themselves |
| **Task Manager** | CPU, memory, disks and processes of a Linux server, with nothing to install on it |
| **Docker** | Containers of the server you are connected to |
| **Sessions** | Folders and search, with import from PuTTY and OpenSSH |
| **Look** | Light and dark themes, a theme per server, your own colours, animated wallpapers, falling snow or petals |

<p align="center"><img src="assets/themes.gif" width="80%" alt="Six of the themes"></p>

## AI assistant

Ask about the output in front of you, or have a command written. Every command gets **Copy** and **Insert** buttons,
risky ones are marked, and nothing ever runs until *you* press Enter.

<p align="center"><img src="assets/assistant.png" width="88%" alt="The assistant explains why nginx does not start"></p>

Connecting takes three steps: choose who answers, paste a key, pick a model from the list.

| Provider | You need |
| :-- | :-- |
| Claude (Anthropic) | An API key, or an `ant auth login` sign-in |
| OpenAI, Gemini, Groq, OpenRouter | An API key |
| Ollama | Nothing, the model runs on your PC |
| Custom API | The address of any OpenAI-compatible server, such as LM Studio or vLLM |

The assistant is optional. Without a provider it is simply off.

## Companions

Seven pixel art characters who type when you type, cheer, worry about errors and nap when you pause.
Allow it, and yours answers questions too. Don't want company? One click and the terminal is yours alone.

<p align="center"><img src="assets/pets.gif" width="100%" alt="Hana, Yuki, Rin, Mika, Miku, Teto and Santa"></p>
<p align="center"><img src="assets/companion.gif" width="52%" alt="Teto explains that the disk is full"></p>

### Christmas mode

Scarves and hats for everyone, snow, fairy lights and a theme to match. One switch turns it on, and off again.

<p align="center"><img src="assets/winter.gif" width="100%" alt="The companions in winter clothes between a tree and a snowman"></p>
<p align="center"><img src="assets/christmas.gif" width="80%" alt="The start page in Christmas mode"></p>

## Is it safe?

A fair question for any `.exe`. Here is what you can check, and what the program does.

**Check your download.** Every file has a `.sha256` file next to it. Compare it with:

```powershell
Get-FileHash .\MobaSSH-Setup-*.exe -Algorithm SHA256
```

**What it connects to**

- The servers you open
- GitHub, to look for updates. You can switch that off
- The AI provider you chose, only when you ask something. Terminal text goes along only if you attach it, and passwords and keys in known formats are removed first
- Discord on your own PC, for Rich Presence status. Never shows server names or addresses (can be turned off in Settings)

**What it stores.** Settings and sessions are in `%APPDATA%\MobaSSH`. Saved passwords and API keys are encrypted by Windows for your account (DPAPI).

**Removing it.** Windows Settings → Apps → MobaSSH → Uninstall.

## Updates

MobaSSH looks for a new version when it starts and shows what changed. Updates are checked against their SHA-256 before they are installed.
You can also use **Help → Check for updates**. All versions are on the [releases page](https://github.com/EnesWasTaken/mobassh-releases/releases).

## Questions and bugs

[Open an issue](https://github.com/EnesWasTaken/mobassh-releases/issues/new) and tell what you did and what happened. A screenshot helps; please hide addresses and passwords.

---

<p align="center"><sub>Hana, Yuki, Rin, Mika · Miku © Crypton Future Media, Teto © TWINDRILL (fan art)</sub></p>
