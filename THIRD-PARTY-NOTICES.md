# Third-party notices

**SNDM Download Manager 1.15.0-1 v26120510**

SNDM is the work of Shubhadeep Naskar, but it is built on libraries written by
other people. This page lists every one of them that is inside the 1.15.0-1
installer (`Executable/setup.exe`), with the licence it comes under. The full
licence texts are in the [`third-party-licenses`](third-party-licenses) folder.

**Their licences govern their own code.** Where a library's licence gives you a
right that SNDM's own [`LICENSE`](LICENSE) would otherwise hold back, that right
stands for that library (see `LICENSE` section 6). SNDM's licence covers only
the author's own work.

This list was made from the installed files themselves: every program and
library in the installer was opened and the libraries it loads were read out,
so nothing is listed that is not shipped, and nothing shipped is left out.

---

## Libraries shipped as separate files

| Component | Version | What SNDM uses it for | Licence | Full text |
|---|---|---|---|---|
| **Qt** (Core, Gui, Widgets, Network, Svg, and their plugins) | 6.8.3 | Every window of SNDM, of setup and of the uninstaller | **GNU LGPL v3** | [Qt](#qt-and-the-gnu-lgpl-v3) below |
| **libcurl** | 8.21.0 | HTTP, HTTPS and FTP transfers | curl licence (MIT-style) | [curl.txt](third-party-licenses/curl.txt) |
| **OpenSSL** (libcrypto) | 3.6.4 | Hashes and encryption primitives | Apache License 2.0 | [OpenSSL.txt](third-party-licenses/OpenSSL.txt) |
| **libsodium** | 1.0.22 | Sealing saved secrets (cookies, proxy logins) on disk | ISC | [libsodium.txt](third-party-licenses/libsodium.txt) |
| **pugixml** | 1.16 | Reading XML, such as DASH manifests | MIT | [pugixml.txt](third-party-licenses/pugixml.txt) |
| **libarchive** | 3.8.7 | The File Compressor's archive formats | BSD 2-Clause (a few files under other permissive terms, listed in the text) | [libarchive.txt](third-party-licenses/libarchive.txt) |
| **zlib** | 1.3.2 | Deflate compression | zlib licence | [zlib.txt](third-party-licenses/zlib.txt) |
| **bzip2** (libbzip2) | 1.0.8 | bzip2 compression | bzip2 licence (BSD-style) | [bzip2.txt](third-party-licenses/bzip2.txt) |
| **XZ Utils** (liblzma) | 5.8.3 | xz / LZMA compression | BSD Zero Clause (0BSD) | [xz-liblzma.txt](third-party-licenses/xz-liblzma.txt) |
| **LZ4** | 1.10.0 | LZ4 compression | BSD 2-Clause | [LZ4.txt](third-party-licenses/LZ4.txt) |
| **Zstandard** | 1.5.7 | zstd compression | BSD 3-Clause (offered as BSD or GPLv2; used under BSD) | [Zstandard.txt](third-party-licenses/Zstandard.txt) |
| **Microsoft Visual C++ Runtime** (`vcruntime140*.dll`, `msvcp140*.dll`, `concrt140.dll`) | 14.51 | The C++ runtime every program needs | Microsoft Visual C++ Redistributable terms | Microsoft's terms |
| **DirectX Shader Compiler** (`dxcompiler.dll`, `dxil.dll`) | 1.8.2502 | Placed beside Qt for its Direct3D drawing; from the Windows SDK's redistributable folder | Microsoft Windows SDK redistribution terms | Microsoft's terms |

## Code compiled into SNDM's own programs

| Component | Version | What SNDM uses it for | Licence | Full text |
|---|---|---|---|---|
| **JSON for Modern C++** (nlohmann/json), © 2013-2025 Niels Lohmann | 3.12.0 | Reading the JSON data that web pages carry | MIT | [nlohmann-json.txt](third-party-licenses/nlohmann-json.txt) |
| **stb** (`stb_image`, `stb_image_write`, `stb_image_resize2`), Sean Barrett and contributors | 2024-07-29 | Reading, resizing and writing pictures in the Tools | MIT, or public domain, at your choice | [stb.txt](third-party-licenses/stb.txt) |
| **VP8 tables from RFC 6386** | 2011 | The constant tables of SNDM's own WebP decoder | Simplified BSD (IETF Trust) | [RFC-6386-VP8-tables.txt](third-party-licenses/RFC-6386-VP8-tables.txt) |

## Qt and the GNU LGPL v3

SNDM uses **Qt 6.8.3**, the official, **unmodified** binaries of the Qt Project,
under the **GNU Lesser General Public License version 3**.

- Qt is **linked dynamically**. Its libraries are the separate files
  `Qt6Core.dll`, `Qt6Gui.dll`, `Qt6Widgets.dll`, `Qt6Network.dll`,
  `Qt6Svg.dll` and the plugin folders beside them in SNDM's `bin` folder. You
  may replace them with your own build of Qt 6.8 and SNDM will use it; that is
  your right under the LGPL, whatever SNDM's own licence says.
- **Qt's source code** for this version is published by the Qt Project at
  <https://download.qt.io/archive/qt/6.8/6.8.3/>. On request, the author will
  also supply a copy of the same Qt source. Ask through
  <https://www.shubhadeepnaskar.com>.
- The texts of the GNU LGPL v3 and of the GNU GPL v3 it builds on are at
  <https://www.gnu.org/licenses/lgpl-3.0.html> and
  <https://www.gnu.org/licenses/gpl-3.0.html>.
- This covers Qt's code only. It gives no right to SNDM's own source code,
  which is not distributed.

Qt itself contains code from other projects, each under its own permissive
licence, among them: PCRE2 (BSD), zlib (zlib), libpng (libpng), libjpeg-turbo
(IJG and BSD 3-Clause), FreeType (FreeType Project License), HarfBuzz (MIT),
double-conversion (BSD 3-Clause), TinyCBOR (MIT), the Unicode Character
Database (Unicode License v3), libpsl (BSD 3-Clause) and the Public Suffix List
data (Mozilla Public License 2.0). The complete list, with every notice, is in
Qt's documentation under **"Licenses Used in Qt"** for Qt 6.8, and in the
software bill of materials that the Qt Project publishes with Qt 6.8.3.

## Not in SNDM

- **No AGPL code.** SNDM's PDF tools use a PDF engine written by the author.
  MuPDF and jbig2dec, which are under the GNU Affero GPL, are not part of any
  SNDM release.
- **No external programs.** SNDM joins and repacks video and audio with its
  own code; it does not ship or call any outside media tool.
- **No fonts.** SNDM ships no font files and uses the fonts already on your
  computer.
- **No stock artwork.** SNDM's icons, logo and every other image in its
  interface are original works by Shubhadeep Naskar. See
  [COPYRIGHT.md](COPYRIGHT.md).

## Acknowledgement

The **Sundarban** and **Palmleaf** themes were drawn up after looking at
**Ravenwood**, a VS Code theme by *sainnhe* (MIT), and the Everforest family it
belongs to. No file, code or colour table was copied: SNDM's palettes have
their own roles, values and contrast checks. The debt is to the idea, a warm,
low-saturation forest palette, and it is recorded here because that is what
acknowledging an influence looks like.

## Trademarks

Qt is a trademark of The Qt Company Ltd. OpenSSL is a trademark of the OpenSSL
Software Foundation. Microsoft, Windows, DirectX and Visual C++ are trademarks
of the Microsoft group of companies. Every other name above belongs to its
owner. Naming them here says what SNDM is built with; it does not mean any of
them endorses SNDM.
