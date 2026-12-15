# Hearsay

**Press Ctrl+Alt+S to hear selected text. Press Ctrl+Alt+D to dictate at the cursor.**

Hearsay is a free Windows and Linux app for reading aloud and typing with your voice. Highlight a paragraph in a web page, PDF or email to listen to it. Click in an editable field to see English words appear while you speak.

Both speech models run on your computer. Hearsay requires no account or subscription and sends no audio or text to a transcription service.

This repository hosts the **ready-to-run downloads**. The source code lives at **[Gouldy-C/hearsay](https://github.com/Gouldy-C/hearsay)**.

---

## ⬇️ Download

| System | Download |
|--------|----------|
| **Windows 10 / 11** (64-bit) | **[hearsay-windows-x64-setup.exe](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-windows-x64-setup.exe)** (installer, recommended) |
| Windows, no install | [hearsay-windows-x64-portable.zip](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-windows-x64-portable.zip) |
| **Ubuntu 24.04+ / Debian 13+** (64-bit) | **[hearsay-linux-amd64.deb](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-linux-amd64.deb)** |
| **Other Linux** (x86-64) | **[hearsay-linux-x64.tar.gz](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-linux-x64.tar.gz)** |

These links always point to the newest version. Checksums are in [`SHA256SUMS.txt`](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/SHA256SUMS.txt).

The first launch downloads the voice model (about 350 MB). The first press of **Ctrl+Alt+D** downloads the optional dictation model (about 475 MB). Each feature works offline after its download.

---

## What it does

- **Live dictation** types as you speak in supported text fields. [Set up your microphone and try it](#live-dictation).
- 🗣️ **Reads any highlighted text aloud:** select text, press **Ctrl+Alt+S**, listen. Pressing it again on new text interrupts the old reading and starts the new one.
- 🎙️ **Natural voices:** 28 English voices with US and UK accents, female and male. Keep a favorite female and a favorite male voice one click away in the tray menu, and preview any voice before choosing it.
- ⚡ **Starts almost instantly:** the first few words are spoken a fraction of a second after the hotkey. Long text is read sentence by sentence while the rest is prepared in the background.
- 🌐 **Works in almost any app:**
  - browsers, Word, LibreOffice and PDF readers;
  - code editors and terminals;
  - email and chat apps.
- 🧠 **Reads text the way a person would:**
  - spells out numbers, money, dates, times and common abbreviations ("$5.99" becomes "five dollars and ninety-nine cents");
  - joins lines that were wrapped or hyphenated;
  - skips Markdown symbols and bullets;
  - can say "link to example.com" instead of reading out a long URL.
- 🎧 **Headphone-friendly:** Bluetooth headphones often mute themselves during silence and swallow the first word. Hearsay detects them and wakes them up first, so you hear every word.
- ⏯️ **Full control:** stop, pause/resume, faster and slower hotkeys all take effect immediately. It can also read whatever is on the clipboard.
- 🔒 **Private by design:**
  - fully offline, with no telemetry;
  - dictation rejects fields identified as passwords and leaves the clipboard alone.
- ⚙️ **Easy to adjust:** the tray menu follows your system's light or dark theme, and has a **Settings** submenu for every option. Changes apply immediately, with no config files needed.
- 🆓 **Free and open source** (GPL-3.0).

---

## Install

### Windows 10 / 11

1. Download **[hearsay-windows-x64-setup.exe](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-windows-x64-setup.exe)** and run it.
2. Click through the short setup wizard. **No administrator rights are needed**, because Hearsay installs just for your user account.

Setup:

- installs Hearsay to `%LOCALAPPDATA%\Programs\Hearsay`;
- adds it to the Start Menu, plus a desktop icon if you want one;
- optionally starts it when you sign in (on by default);
- launches it.

A speaker icon appears in the system tray (you may need to click the **^** arrow next to the clock to see it). Hover over it to watch the one-time voice download. When it says **Ready**, highlight some text anywhere and press **Ctrl+Alt+S**.

> **"Windows protected your PC"?** Windows shows this for new apps it hasn't seen often yet. Click **More info → Run anyway**.

**Portable version:** if you'd rather not install anything, download **[hearsay-windows-x64-portable.zip](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-windows-x64-portable.zip)**. Unzip it anywhere and double-click `hearsayw.exe`. It runs from that folder until you quit it from the tray icon.

**Uninstall:** **Settings → Apps → Installed apps → Hearsay → Uninstall**. The uninstaller asks whether to also delete your settings and the downloaded voice.

### Ubuntu 24.04+ / Debian 13+

Download **[hearsay-linux-amd64.deb](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-linux-amd64.deb)**, then in a terminal in your Downloads folder:

```sh
sudo apt install ./hearsay-linux-amd64.deb
hearsay install
```

`hearsay install`:

- downloads the voice;
- adds **Ctrl+Alt+S** and the other hotkeys to GNOME's keyboard shortcuts;
- turns on start at login;
- starts Hearsay.

**Uninstall:** `hearsay uninstall --purge && sudo apt remove hearsay`. `--purge` also deletes your settings and the voice.

### Other Linux distributions (x86-64)

Download **[hearsay-linux-x64.tar.gz](https://github.com/Gouldy-C/hearsay-releases/releases/latest/download/hearsay-linux-x64.tar.gz)**, then:

```sh
tar xzf hearsay-linux-x64.tar.gz
./hearsay-*-linux-x64/install.sh
```

This installs Hearsay to `~/.local/bin`, adds an app-menu entry, and does the same setup as `hearsay install`. No root needed.

**Uninstall:** `hearsay uninstall` (add `--purge` to also delete settings and the voice).

> **Linux desktop support:**
> - **GNOME** (Ubuntu's default desktop), on Wayland or Xorg: hotkeys are set up automatically.
> - **Other X11 desktops:** hotkeys register directly.
> - **Other Wayland desktops** (KDE Plasma, Sway, Hyprland): bind `hearsay speak`, `hearsay dictate` and `hearsay stop` to separate keys in your desktop's keyboard settings.
>
> Hearsay finds the highlighted text through the desktop accessibility bus (AT-SPI), or else through the "middle-click" selection.

### Verifying your download (optional)

Each release includes `SHA256SUMS.txt`. To check a file:

```powershell
# Windows (PowerShell)
Get-FileHash .\hearsay-windows-x64-setup.exe -Algorithm SHA256
```

```sh
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## Using Hearsay

### Live dictation

1. Press **Ctrl+Alt+D** once to download the optional speech recognition model (about 475 MB). Check the tray or `hearsay status` for progress. Setup leaves the microphone off.
2. Click where you want to type, for example in an email draft, chat box or document. Press **Ctrl+Alt+D** again. Wait for **Listening** in the tray before speaking. The first session takes a moment to load.
3. Speak in English. Words appear at the cursor while you talk. Hearsay uses the default microphone. You can pause between phrases.
4. Press **Ctrl+Alt+D** to finish the last word and stop. **Ctrl+Alt+X** discards pending speech immediately. Text already typed stays in the field.

You can also use **Start dictation** in the tray. The speaker icon changes to a red dot when the microphone is listening. Change the shortcut under **Settings → Hotkeys → Live dictation** if your desktop already uses it.

Keep the same field focused. Hearsay stops if it detects a focus change and refuses fields identified as passwords. It leaves the clipboard alone. Hearsay keeps audio in memory and does not save recordings or log transcripts. The destination app handles dictated text like other text you type.

- **Windows** uses UI Automation to check focus and sends Unicode keyboard input. Elevated windows and controls that reject simulated typing may block it. Check **Settings → Privacy & security → Microphone** for desktop app access.
- **Linux** requires accessibility support and a field that implements AT-SPI EditableText. Enable accessibility in Hearsay and refocus the field if necessary. Some browsers, terminals and custom editors expose read-only accessibility interfaces.

### Hotkeys

| Keys | Action |
|------|--------|
| **Ctrl+Alt+S** | **Read the highlighted text** |
| **Ctrl+Alt+D** | Start or finish live dictation |
| Ctrl+Alt+X | Stop reading or cancel pending dictation |
| Ctrl+Alt+P | Pause / resume |
| Ctrl+Alt+= | Read faster |
| Ctrl+Alt+- | Read slower |
| Ctrl+Alt+C | Read the clipboard |

Every hotkey can be changed from the tray menu (**Settings → Hotkeys**).

### Tray menu

Click the speaker icon in the system tray for:

- **Start dictation** or **Finish dictation** controls the microphone.
- **Female voice / Male voice:** your two favorite voices, one click each. Choosing a voice plays a short preview.
- **More voices:** all 28 voices, grouped by accent (US / UK) and gender. The one you pick becomes your featured voice for that gender.
- **Speed:** 0.75× to 2×.
- **Settings ▸:**
  - **Volume** and **Start speaking** (how quickly speech begins).
  - **Headphones & audio wake-up:** extra wake-up time for Bluetooth headphones, and how long to keep them awake between readings.
  - **Hotkeys:** pick from ready-made key combinations for each action.
  - **Reading:**
    - say "No text selected" when nothing is highlighted;
    - read links as "link to site";
    - skip Markdown symbols;
    - set the longest selection to read.
  - **Getting the selected text:** how Hearsay grabs the selection, for apps that need special handling.
  - **CPU threads** used by the voice.
  - **Start at login**, **Open settings file…**, **Open log file…**, **Reset all settings to defaults**.
- **Quit Hearsay.**

### Voices

There are 28 English voices: American and British, female and male. Some favorites:

| Voice | Accent | |
|-------|--------|-|
| Heart (`af_heart`, the default) | US | female |
| Bella (`af_bella`) | US | female |
| Michael (`am_michael`) | US | male |
| Fenrir (`am_fenrir`) | US | male |
| Emma (`bf_emma`) | UK | female |
| George (`bm_george`) | UK | male |

Run `hearsay voices` to list them all. To hear and compare them, run `hearsay samples --all`, which saves a short WAV clip of each voice to `./voice-samples`.

### Command line

Everything in the tray is also available from a terminal. On Windows, tick **Add the "hearsay" command to my terminal (PATH)** during setup, then open a new terminal. Without it, run `hearsay.exe` from `%LOCALAPPDATA%\Programs\Hearsay`.

```text
hearsay start | quit | status       start / stop / check the background service
hearsay dictate                     start or finish dictation (first use downloads the model)
hearsay speak                       read the highlighted text (what Ctrl+Alt+S does)
hearsay say "Hello there"           read some text aloud (also: --file notes.txt, or pipe text into `hearsay say -`)
hearsay stop | pause | faster | slower | read-clipboard | toggle-voice
hearsay voices                      list all voices
hearsay voice am_michael            switch voice (by id, or by name: "Michael")
hearsay speed 1.25                  set the speaking speed, 0.5 – 2.0
hearsay samples [--all]             save WAV samples of the voices to compare them
hearsay doctor                      check your setup and report any problems
hearsay autostart on|off            start at login
hearsay install | uninstall         per-user install / removal
```

---

## Where Hearsay keeps its files

| | Windows | Linux |
|-|---------|-------|
| Settings | `%APPDATA%\hearsay\config.toml` | `~/.config/hearsay/config.toml` |
| Voice and dictation models | `%LOCALAPPDATA%\hearsay\models\` | `~/.local/share/hearsay/models/` |
| Log | `%LOCALAPPDATA%\hearsay\hearsay.log` | `~/.local/share/hearsay/hearsay.log` |

Most people never need to touch the settings file, because the tray's **Settings** menu covers every option. It's plain text if you want to edit it by hand.

---

## Troubleshooting

**Start with `hearsay doctor`.** It checks:

- the voice and dictation models;
- audio output;
- hotkeys;
- the background service.

If that doesn't explain it, open the log from the tray (**Settings → Open log file…**). Every press of Ctrl+Alt+S is logged with how the text was captured, or why nothing was.

| Problem | Fix |
|---------|-----|
| The first word is cut off (usually Bluetooth headphones) | Tray → **Settings → Headphones & audio wake-up**: give Bluetooth more wake-up time. |
| A short delay before speech starts | Tray → **Settings → Headphones & audio wake-up**: keep the headphones awake longer between readings. |
| "No text selected" | Make sure the text is really highlighted. On Windows, apps running as administrator can't be read by normal apps. |
| A Chrome or Electron app reads nothing on Linux | Start the app with `--force-renderer-accessibility`. |
| Dictation does not type | Check the tray for **Listening**, confirm microphone access, and try a standard text field. On Linux, enable accessibility before focusing the field. |
| Ctrl+Alt+S does nothing | Run `hearsay doctor`. Another app may already be using that key; pick a different one under **Settings → Hotkeys**. |
| Windows "protected your PC" warning | Click **More info → Run anyway**. |

---

## System requirements

- **Windows:** Windows 10 or 11, 64-bit.
- **Linux:** x86-64 with glibc 2.39 or newer (Ubuntu 24.04+, Debian 13+, Fedora 40+ and similar), and a PulseAudio, PipeWire or ALSA sound setup.
- **Disk:** allow 2 GB of free space for the app, both models and temporary downloads.
- **CPU and memory:** any modern CPU. The voice runs on the CPU (no GPU needed) and uses up to about 450 MB of RAM while speaking.
- **Microphone:** required for dictation. Hearsay uses your default input device.
- **Internet:** required for the initial model downloads.

---

## How it works

1. **Capture:** when you press the hotkey, Hearsay asks the focused app for its selected text.
   - **Windows** uses UI Automation, which never touches your clipboard. If an app doesn't support it, Hearsay can copy the selection and try to restore the previous clipboard contents.
   - **Linux** uses the AT-SPI accessibility bus, or the PRIMARY selection (what middle-click pastes).
2. **Clean up:**
   - wrapped lines and hyphenated words are joined back together;
   - bullets, Markdown and links are tidied;
   - numbers, money, dates and abbreviations are spelled out.
3. **Pronounce:** words are looked up in Kokoro's pronunciation dictionary. Unknown words, such as names and jargon, are handled by espeak-ng.
4. **Speak:** the first few words are synthesized immediately and start playing while the rest is prepared. Stop, pause, speed and voice changes take effect right away.

The voice model is [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) v1.0. It's downloaded from the [sherpa-onnx model releases](https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models), and its SHA-256 checksum is verified before use.

Dictation uses [NVIDIA Nemotron 3.5 ASR Streaming 0.6B](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) with the English language setting. Hearsay downloads the [160 ms INT8 export](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) separately and verifies its SHA-256 before extraction. The 160 ms chunk size describes the model. Actual typing delay depends on the audio device, processor and speech. The model is licensed under [OpenMDW 1.1](https://openmdw.ai/license/1-1/).

---

## Source code, issues and license

- **Source code and build instructions:** [github.com/Gouldy-C/hearsay](https://github.com/Gouldy-C/hearsay)
- **Bug reports and feature requests:** [github.com/Gouldy-C/hearsay/issues](https://github.com/Gouldy-C/hearsay/issues)

Hearsay is free software, licensed under the **GNU General Public License v3.0 or later**. The complete source code for every release is available in the source repository. The Kokoro voice model is licensed under Apache-2.0.
