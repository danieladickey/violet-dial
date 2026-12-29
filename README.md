# Violet Dial

A small desktop window for the web softphone, with real call pop-ups, music that pauses for calls, and files your AI helper can read. For Windows and Linux. Not affiliated with or endorsed by the phone service. [License](LICENSE.txt).

## Contents

- [Install on Windows](#install-on-windows-1-minute)
- [Install on Linux](#install-on-linux-2-minutes)
- [Step 5 (optional): Live call transcript](#step-5-optional-live-call-transcript)
- [Step 6 (optional): Use it with an AI helper](#step-6-optional-use-it-with-an-ai-helper)
- [Good to know](#good-to-know)
- [Privacy](#privacy)
- [Trouble?](#trouble)
- [Report a bug or idea](#report-a-bug-or-idea)
- [What it works with](COMPATIBILITY.md)

## Install on Windows (1 minute)

1. **Plug in your headset first.** the phone service only offers your microphone when the app opens if it's already connected. (If you forget, pick it later in Settings > Sound.)
2. Press the **Windows key**, type **PowerShell**, and press **Enter**.
3. Copy this whole line, paste it into the PowerShell window (right-click pastes), and press **Enter**:

```
powershell -ExecutionPolicy Bypass -Command "[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; irm https://raw.githubusercontent.com/danieladickey/violet-dial/main/install.ps1 -OutFile $env:TEMP\vd-install.ps1; & $env:TEMP\vd-install.ps1"
```

It downloads the latest Violet Dial, checks it, adds Start menu and Desktop shortcuts, and opens it. You can read the script first: [install.ps1](install.ps1). Run it again any time to update. If the line fails or shows an error, do it by hand instead: download **VioletDial.exe** from the [latest release](https://github.com/danieladickey/violet-dial/releases/latest) (see "Prefer to do it by hand?" below).

4. Log in with your phone login: your extension `@` your company (like `1000@yourcompany`) and your phone password. Choose **Save** when Violet Dial asks "Save your phone password in Violet Dial?" and it logs in for you from then on. Said **Not now**? It asks again the next time you log in by hand.
5. *(Optional)* If your organization gave you a file, load it: **⋯** > **Settings** > **Account** > **Load organization file…**
6. *(Optional)* Turn on the live call transcript: [Step 5](#step-5-optional-live-call-transcript).
7. *(Optional)* Connect an AI helper: [Step 6](#step-6-optional-use-it-with-an-ai-helper).

Prefer to do it by hand? Download **VioletDial.exe** from the [latest release](https://github.com/danieladickey/violet-dial/releases/latest) (ignore the "Source code" links), put it somewhere permanent (like `C:\Users\<you>\Apps\`), and double-click it. Windows may say "unknown publisher" (the app isn't code-signed yet): click **More info**, then **Run anyway**.

Needs Windows 10 or 11 (64-bit). Nothing else to install.

## Install on Linux (2 minutes)

Linux has the same features and version number as Windows, and both come out together. It passed its automated tests on Ubuntu 24.04 but hasn't been used on a real call yet. Tell Daniel what breaks.

1. **Plug in your headset first.** the phone service only offers your microphone when the app opens if it's already connected. (If you forget, pick it later in Settings > Sound.)
2. Download **violet-dial-x.y.z-x86_64.AppImage** from the [latest release](https://github.com/danieladickey/violet-dial/releases/latest).
3. Put it somewhere permanent (like `~/Apps/`) and make it runnable: right-click > Properties > **Executable as Program**, or run this in a terminal:

   ```
   chmod +x violet-dial-*.AppImage
   ```

4. Double-click it (or run it in a terminal). Log in as above. If GNOME asks you to choose a password for a new keyring, that's where Violet Dial stores your saved password, encrypted.
5. *(Optional)* Turn on the live call transcript: [Step 5](#step-5-optional-live-call-transcript).
6. *(Optional)* Connect an AI helper: [Step 6](#step-6-optional-use-it-with-an-ai-helper).

Needs 64-bit Intel/AMD Linux (tested on Ubuntu 24.04). Optional, for music pause and the speaker/microphone pickers:

```
sudo apt install playerctl pulseaudio-utils
```

## Step 5 (optional): Live call transcript

Read [Privacy](#privacy) first: it's off until you turn it on. It needs Whisper, a free speech-to-text program (about 160 MB, not bundled). Open **⋯** > **Settings** > **AI helper** and click **Install the speech-to-text helper**; it downloads and checks everything. On Linux it builds Whisper first (a few minutes), so run `sudo apt install build-essential cmake curl` once before clicking. Pick **Better for accents** there if callers are hard to understand, and use **My words** to add names and terms it should expect. It uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT license) and its English model; it all stays on your computer. Since 2.4.8 it also adds a 57 MB language model that tells your AI helper when a caller speaks Spanish (if Whisper was already installed, a **Download the language model** button sits under the Spanish switch). Turn on **Spanish caller translation** there too, and a Spanish-speaking caller's words are written in Spanish so your AI helper can translate them.

You can also run the script yourself instead of using the button.

**Windows only** (paste into PowerShell):

```
powershell -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/danieladickey/violet-dial/main/install-whisper.ps1 | iex"
```

**Linux only** (builds Whisper in a few minutes). In a terminal, first install what it needs:

```
sudo apt install build-essential cmake curl
```

Then run the script (Linux):

```
curl -fsSL https://raw.githubusercontent.com/danieladickey/violet-dial/main/install-whisper.sh | bash
```

**Better for accents** (for example Indian or Spanish accents; about 190 MB, a little slower). Easiest: in **Settings** > **AI helper**, pick **Better for accents**, click **Install the speech-to-text helper**, then **Save**. Or paste one line, then pick **Better for accents** in Settings:

**Windows only** (PowerShell):

```
$env:WHISPER_MODEL='better'; irm https://raw.githubusercontent.com/danieladickey/violet-dial/main/install-whisper.ps1 | iex
```

**Linux only**:

```
curl -fsSL https://raw.githubusercontent.com/danieladickey/violet-dial/main/install-whisper.sh | WHISPER_MODEL=better bash
```

The scripts: [install-whisper.ps1](install-whisper.ps1), [install-whisper.sh](install-whisper.sh).

## Step 6 (optional): Use it with an AI helper

Violet Dial writes your calls (who, when, how long, hold, transfers, line problems) to files on your computer. Any AI that can read files on your computer can use them: Claude Code, Codex CLI, Gemini CLI, and similar. Web chats (claude.ai, ChatGPT in a browser) can't.

1. In Violet Dial, open **⋯** > **Help** > **Using an AI helper?** and click **Copy that**.
2. Paste it into your AI once. It reads like this (with your own user name in place of `<you>`):

   Windows:

   ```
   Read C:\Users\<you>\AppData\Local\VioletDial\AGENTS.md and follow it to see my phone calls.
   ```

   Linux:

   ```
   Read /home/<you>/.config/Violet Dial/AGENTS.md and follow it to see my phone calls.
   ```

3. To make it remember, put the same sentence in the AI's own instructions file (Claude Code: `~/.claude/CLAUDE.md`; Codex: `~/.codex/AGENTS.md`).

`AGENTS.md` explains every file, so you don't have to.

## Good to know

- Keep Violet Dial in the tray (the X button) to keep getting call pop-ups; quitting it stops them.

- It updates itself: it checks when it opens and once a day, downloads quietly, and restarts into the new version when you are not on a call, have left the PC alone for 10 minutes, and are outside your work hours (after 3 days, at any such quiet moment), or the next time it opens. If the new version fails to start, the old one comes back. (Windows; the Linux beta installs it the next time it opens.)
- Click the **⋯** button on the blue title bar: **Features** shows what it does, **Help** has quick fixes, **Settings** has the rest.
- What it has been tested with (Windows, Linux, softphones, AI helpers): [COMPATIBILITY.md](COMPATIBILITY.md).
- Let people see you are on the phone: **⋯** > **Settings** > **Calls** > **Show an "on a call" light during calls** (a red border, a small badge, or both) (Windows only; Linux does not have it yet).
- Off the phone queue? **⋯** > **Direct calls only** keeps queue and shared-line calls silent. Calls to your own extension and transfers to you still ring.
- Close any other web softphone (browser tab, another copy) first. the phone service allows one at a time.

## Privacy

- Calls, names, and numbers stay on your computer, in the folder above. Violet Dial sends them nowhere. (If you use an AI helper, they go to whoever runs that AI, so use one your work allows.)
- **Live call transcript** is off by default. When on, it writes text only (no audio is saved) for answered calls, and deletes it after 60 minutes (adjustable).
- **Check your employer's rules and the law before turning it on.** Some states require everyone on a call to agree to a recording or transcript. Violet Dial only transcribes US numbers from one-party-consent states, but an area code is where a number was issued, not where the caller is. This is not legal advice.

## Trouble?

- **Says Unregistered:** connect your headset, close other web phones, then **⋯** > **Refresh**.
- **No call pop-ups:** turn off Do not disturb, then (Windows) **Settings** > **Send a test pop-up**.

## Report a bug or idea

Open an issue: https://github.com/danieladickey/violet-dial/issues/new/choose (needs a free GitHub account), or email danieladickey@gmail.com.

© 2026 Violet Services LLC. Read the [license](LICENSE.txt) (also in the app: ⋯ menu > About). The source code isn't published here.
