<div align="center">

# SNDM Download Manager

**A fast download manager and download accelerator for Windows**

Version **1.15.0-1** · Windows 10 and 11 (64-bit) · Free to use

[**Download the installer**](Executable/setup.exe) ·
[Release notes](RELEASE-NOTES-1.15.0-1.md) ·
[Check your download](#check-your-download) ·
[Screenshots](#screenshots)

<img src="Demo/01-main-window-light.png" alt="SNDM's main window" width="900">

*Made with ❤️ by Shubhadeep Naskar, for all who need it.*

</div>

---

## What SNDM is

SNDM splits each file into pieces and downloads them over several connections
at once, so it finishes sooner. It picks up from where it stopped after a pause,
a crash, a lost connection or a restart. It catches downloads and videos from
your browser, joins a stream's video and audio into one ordinary file, and keeps
everything sorted into folders.

Everything SNDM does, it does with its own code. There is nothing else to
install, no account, no advertising and no tracking.

## What's new in 1.15.0-1

- **Auto-catch.** With it on, the browser extension lists in SNDM's Add URL
  window what the pages you open can download, unticked. Nothing is downloaded
  until you tick rows and add them.
- **Site lists** in the browser extension: sites where SNDM is off, and sites
  without auto-catch.
- **A (?) beside every option in Settings**, saying what the option does and
  what it needs.
- **Faster streamed videos.** An HLS stream becomes its MP4 or MKV straight from
  its downloaded pieces, writing much less to the disk.

The full list is in the [release notes](RELEASE-NOTES-1.15.0-1.md).

## Features

### Downloading
- Up to **32 connections** for one file (8 by default), each fetching its own
  part.
- **Resume** after a pause, a crash, a dropped connection or a restart.
- Automatic **retries** for network blips, and one connection for servers that
  refuse pieces.
- Several downloads at once, a **queue**, a **scheduler** (start and stop
  times, chosen days) and, when done, exit or shut down.
- A **speed limiter** for all downloads together and for each one on its own.
- An optional **SHA-256 check** of the finished file.
- The **size before the download starts**, and, when one fails, a plain account
  of **what was tried**.

### Streams and video
- **HLS** (`.m3u8`), **DASH** (`.mpd`), **HTTP/HTTPS** and **FTP**.
- Video pages, playlists and channels read for their videos; choose the
  **quality**, **format** and **audio language**.
- Video and audio **joined into one MP4 or MKV by SNDM itself**. Nothing is
  decoded or re-encoded: the streams are moved into the file exactly as they
  came.
- **Subtitles** beside the video or inside it, **title and artist** written
  into the file, and the **thumbnail as cover art**.

### The browser
- An extension for **Microsoft Edge, Google Chrome and Brave** that catches
  downloads and videos and hands them to SNDM.
- **Send to SNDM** from the extension's popup and the right-click menu.
- **Auto-catch** and per-site lists (new in 1.15.0).
- **Watch copied links**: copy a link anywhere and SNDM opens it, ready.
- The browser can never turn catching on by itself: only SNDM's Settings can.

### Keeping things tidy
- **Categories** by file type (video, audio, documents, archives, programs and
  more), each with a folder of its own.
- A file whose name hides what it is gets **its real extension**, read from its
  own bytes. By default, a program hidden behind a document's name
  (`invoice.pdf.exe`) is saved as `invoice.exe`, so it cannot pass for a
  document.
- A file already there is never silently overwritten: the new one is kept
  beside it as " (2)", or SNDM asks.

### Tools
- **File Compressor**: images to a target size or quality, and **ZIP**,
  **tar.gz** and **7z** archives of any size.
- **PDF and image tools**: images to PDF, merge, split, organise, rotate, page
  numbers, JPG ⇄ PNG, PDF to images, crop, compress, and protect with AES-256.
- **Background Remover**: draw a box round the subject.
- **Watermark**: your text on PDFs and images, in any language and font.

### Looks and languages
- Eight themes: **Light**, **Dark**, **Sundarban**, **Palmleaf**, **Peacock**,
  **Marigold**, **Bougainvillea** and **Lagoon**, the contrast themes checked
  against WCAG.
- Your own accent colour, a background image, an edge glow, and window and menu
  opacity.
- **More than 40 languages**, with Bengali written in full.

### The command line
- `SNDM.exe` does in a terminal what the window does: downloads, the queue and
  the Tools, with **Tab completion** in PowerShell.
- SNDM's window has a **console** of its own for SNDM's commands.

### Privacy
- SNDM collects nothing and sends nothing about you anywhere. It talks only to
  the sites you download from.
- Cookies taken from the browser go only to the site they came from, and are
  sealed on your disk. Passwords are never logged.

## Screenshots

| | |
|---|---|
| <img src="Demo/02-main-window-dark.png" alt="Main window, Dark theme" width="420"> | <img src="Demo/03-main-window-sundarban.png" alt="Main window, Sundarban theme" width="420"> |
| Dark theme | Sundarban theme |
| <img src="Demo/04-main-window-lagoon.png" alt="Main window, Lagoon theme" width="420"> | <img src="Demo/05-main-window-bengali.png" alt="Main window in Bengali" width="420"> |
| Lagoon theme | In Bengali |
| <img src="Demo/06-add-url.png" alt="The Add URL window" width="420"> | <img src="Demo/07-properties.png" alt="A download's Properties" width="300"> |
| Adding links | A download's Properties |
| <img src="Demo/08-scheduler.png" alt="The scheduler" width="420"> | <img src="Demo/09-speed-limiter.png" alt="The speed limiter" width="380"> |
| The scheduler | The speed limiter |
| <img src="Demo/10-settings-categories.png" alt="Settings, Categories" width="380"> | <img src="Demo/11-settings-appearance.png" alt="Settings, Appearance" width="380"> |
| Categories | Appearance |
| <img src="Demo/12-settings-help.png" alt="A (?) help box in Settings" width="420"> | <img src="Demo/13-tools-file-compressor.png" alt="The File Compressor" width="420"> |
| A (?) beside every setting | The File Compressor |
| <img src="Demo/14-console.png" alt="SNDM's console" width="420"> | <img src="Demo/15-about.png" alt="About SNDM" width="300"> |
| SNDM's own console | About |

The file names in the screenshots are sample entries.

## Download and install

**You need:** Windows 10 or Windows 11, 64-bit, and about 70 MB of free disk
space.

1. Download **`setup.exe`** from this repository's **Releases** page, or from
   the [`Executable`](Executable) folder.
2. [Check your download](#check-your-download) against the hash below.
3. Run `setup.exe` and follow its pages. At the end it shows what is new in this
   version.

**About the Windows SmartScreen warning.** `setup.exe` is not code-signed, so
Windows may say *"Windows protected your PC"*. Check the file's hash first. If
it matches, choose **More info**, then **Run anyway**. If it does not match,
delete the file and do not run it.

**Updating:** run a newer `setup.exe` over the installed SNDM. Your settings,
your download list and your categories are kept.

**Uninstalling:** Windows Settings > Apps > Installed apps > SNDM > Uninstall.

### The browser extension

The extension comes with SNDM, in its installation folder as
`Extension\Chromium\SNDM-Extension.zip`.

- **Edge:** unzip it into a folder of its own and keep that folder. Open
  `edge://extensions`, turn on **Developer mode**, choose **Load unpacked** and
  pick the folder. Or, with Developer mode on, drop the zip itself onto that
  page.
- **Chrome and Brave:** the same, at `chrome://extensions` or
  `brave://extensions`, where Developer mode is at the top right.

Then, in SNDM, open **Settings > General** and tick **Allow catching downloads
and videos through the browser extension**. Until you do, the extension catches
nothing.

## Check your download

Compare your copy of `setup.exe` with the hash published here before you run
it. If even one byte differs, the hash is completely different.

| File | Size | SHA-256 |
|---|---|---|
| `setup.exe` (SNDM 1.15.0-1 v26120510) | 31,553,536 bytes | `b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a` |

The same line is in [`Executable/SHA256SUMS.txt`](Executable/SHA256SUMS.txt).

**1. Open a window in the folder that holds `setup.exe`.** In File Explorer, go
to that folder (usually **Downloads**), click the address bar at the top, type
`powershell` (or `cmd` for Command Prompt) and press **Enter**. The window opens
already in that folder.

Or open PowerShell or Command Prompt from the Start menu and go to your
Downloads folder:

- in PowerShell: `cd $HOME\Downloads`
- in Command Prompt: `cd /d %USERPROFILE%\Downloads`

**2. Paste one of these lines and press Enter.** If your browser saved the file
under another name, such as `setup (1).exe`, put that name in place of
`setup.exe`, inside the quotes.

**PowerShell** (Windows 10 and 11) - says OK or MISMATCH by itself:

```powershell
if ((Get-FileHash ".\setup.exe").Hash -eq "b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a") { "OK: it matches." } else { "MISMATCH: do not run it." }
```

**Command Prompt** (`cmd.exe`):

```bat
certutil -hashfile "setup.exe" SHA256 | findstr /i "b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a" >nul && echo OK: it matches. || echo MISMATCH: do not run it.
```

**Linux** (with `SHA256SUMS.txt` beside `setup.exe`, or the line typed in):

```bash
sha256sum -c SHA256SUMS.txt
# or
echo "b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a  setup.exe" | sha256sum -c -
```

**macOS:**

```bash
echo "b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a  setup.exe" | shasum -a 256 -c -
```

Each Linux and macOS command prints `setup.exe: OK` when the file matches.

## Licence

SNDM is **free to use**. Its source code is not available.

You may run SNDM for any purpose, on any number of computers, and share the
installer **unchanged**, with its licence and its author's name. You may not
change it, take it apart, rebrand it, sell it, or reuse its icons and logo
outside SNDM. The full terms are in [LICENSE](LICENSE), the **SNDM Licence,
version 2.1**, which is the licence that comes inside the installer.

- [LICENSE](LICENSE) - what you may and may not do
- [COPYRIGHT.md](COPYRIGHT.md) - what is the author's, and SNDM's respect for
  other people's copyright
- [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) - the libraries SNDM is built
  with, and their licences, with full texts in
  [`third-party-licenses`](third-party-licenses)

## Using SNDM responsibly

SNDM is a download accelerator. It does not remove DRM, and it does not get
round a paywall, a sign-in, a CAPTCHA or any other lock. Whether you have the
right to download a file, and to keep or use it, is your own judgement and your
own responsibility, as are the terms of every site you use.

Websites, YouTube among them, may slow, limit or refuse downloads, and may block
the address, network or account used to reach them. That can happen with any
download manager. It is the user's own risk, and the way SNDM reaches a site can
stop working whenever the site changes. See [LICENSE](LICENSE), section 8.

## A few words from me

SNDM is my own project, and I'm sharing it with everyone who needs it.

- **It's free, and it will stay free.** No trial, no fee, no catch.
- **The code isn't public**, as this is my own project, **but the app is free**
  for everyone.
- **Please don't rebrand it or sell it.** Share it as it is, with my name on
  it, as the [licence](LICENSE) asks.
- **I'll be happy as long as you use it.** That's all I ask.
- **If you like it, give it a ⭐ here on GitHub.** It helps other people find
  SNDM.

Thank you for using it.

*Shubhadeep Naskar*

---

<div align="center">

**SNDM Download Manager** - Created by Shubhadeep Naskar
<https://www.shubhadeepnaskar.com>

Copyright (c) 2026 Shubhadeep Naskar. All rights reserved.

*Made with ❤️ for all who need it.*

</div>
