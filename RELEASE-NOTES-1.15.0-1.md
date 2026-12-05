# SNDM Download Manager 1.15.0-1

**1.15.0-1 v26120510 · 5 December 2026 · the first public release**

SNDM is a fast download manager and download accelerator for Windows 10 and 11
(64-bit). It downloads each file over several connections at once, resumes
where it stopped, catches downloads and videos from the browser, and joins a
stream's video and audio into one file, all with its own code.

This is SNDM's first public release: 1.15.0 and a bug fix after it,
1.15.0-1. Everything below is new in it.

## 1.15.0-1

- Bug fix.

## New in 1.15.0

- **Auto-catch.** With it on, the browser extension lists in SNDM's Add URL
  window what the pages you open can download - videos, YouTube videos and
  playlists, audio, images, icons and thumbnails, fonts, documents, archives,
  programs, or the page itself - unticked. Nothing is downloaded or queued until
  you tick rows and add them. Settings has a page of its own, "Auto-catch", to
  allow it and to choose what it lists; the extension's popup has its own switch
  to turn it on and off. Listed YouTube videos are asked for their qualities only
  when you open or add them, one at a time.
- **The browser extension's site lists**, in its options page, and two buttons
  for the open site in its popup. On "Sites where SNDM is off" the extension
  does nothing at all, and the browser keeps its downloads; on "Sites without
  auto-catch" only auto-catch is off. Each list covers a site's subdomains too.
- **A (?) beside every option in Settings.** It says what the option does, what
  changes in SNDM and in the browser extension when it is on or off, and what it
  needs to work. A (?) can be clicked even while its option is greyed.
- **A new option in Settings > Categories:** "Keep the typed name before a
  program's extension (invoice.pdf.exe)". Off, as before, a program hidden
  behind a typed name is saved as invoice.exe; on, the whole name is kept:
  invoice.pdf.exe. It starts off, on new installs and on updates.

## Faster

- A streamed video (HLS) is now made into its MP4 or MKV file straight from its
  downloaded pieces, instead of being written out in full two or three times, so
  it finishes sooner and writes much less to the disk.

## Fixed

- Links inside playlists and pages that carry another address in them are now
  read correctly.
- In Settings > General, the line about memory under "Faster copy from the
  browser" could be cut short in some languages, Bengali among them, when the
  window was at its smallest. It is now shown in full.
- The (?) of "Allow catching downloads and videos through the browser
  extension" also says: if another download manager's browser extension is on
  too, both may download the same file; turn off browser catching in one of
  them.

## Browser extension

This release carries the browser extension **0.4.0**, which auto-catch and the
site lists need. It is in SNDM's installation folder as
`Extension\Chromium\SNDM-Extension.zip`, for Microsoft Edge, Google Chrome and
Brave. How to add it to your browser is in the repository's README, under
"The browser extension".

## Install

1. Download **`setup.exe`** below.
2. Check its SHA-256 (next section).
3. Run it. `setup.exe` is not code-signed, so Windows SmartScreen may show
   "Windows protected your PC": if the hash matches, choose **More info**, then
   **Run anyway**.

An update installs over the SNDM you have and keeps your settings, your
download list and your categories.

**Needs:** Windows 10 or Windows 11, 64-bit, and about 70 MB of free disk
space.

## Check your download

| File | Size | SHA-256 |
|---|---|---|
| `setup.exe` | 31,553,536 bytes | `b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a` |

PowerShell, in the folder that holds `setup.exe` (in File Explorer, type
`powershell` in that folder's address bar and press Enter). If the file was
saved under another name, such as `setup (1).exe`, put that name in place of
`setup.exe`, inside the quotes:

```powershell
if ((Get-FileHash ".\setup.exe").Hash -eq "b37b00c54e6ee1fccddc83fb4e21fafbe7d02c2883fc2ff515d6eb421b19b98a") { "OK: it matches." } else { "MISMATCH: do not run it." }
```

Command Prompt, Linux and macOS commands are in the repository's README,
under "Check your download", and the hash is also in
`Executable/SHA256SUMS.txt`.

## Licence

Free to use; the source code is not available. You may share the installer
unchanged. The repository's `LICENSE`, `COPYRIGHT.md` and
`THIRD-PARTY-NOTICES.md` have the full terms.

*SNDM Download Manager - Created by Shubhadeep Naskar*
<https://www.shubhadeepnaskar.com>
