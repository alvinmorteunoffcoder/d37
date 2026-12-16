<p align="center">
  <img src="docs/punch-logo.png" alt="PUNCH Logo" width="96" />
</p>

<h1 align="center">PUNCH — Direct Google Drive Downloader</h1>

<p align="center">
  <strong>Download public Google Drive folders straight into one folder — lossless, no ZIP splitting, full multi-connection speed.</strong><br/>
  <em>a CharsWare build • Windows 10 / 11 (x64) • <a href="https://thepunch.in">thepunch.in</a></em>
</p>

<p align="center">
  <a href="https://github.com/alvinmorteunoffcoder/punch/releases/latest/download/PUNCH-Setup.exe">
    <img src="https://img.shields.io/badge/Download-PUNCH--Setup%20v1.0.9%20(.exe)-007BFF?style=for-the-badge&logo=windows" alt="Download PUNCH-Setup v1.0.9" />
  </a>
  <a href="https://github.com/alvinmorteunoffcoder/punch/releases/latest">
    <img src="https://img.shields.io/github/v/release/alvinmorteunoffcoder/punch?style=for-the-badge&color=10B981" alt="Latest Release" />
  </a>
</p>

---

## Why PUNCH?

Downloading large public Google Drive folders in a browser splits archives into multiple `.zip` parts and frequently interrupts mid-transfer. **PUNCH** scans any public (*"Anyone with the link"*) Drive folder directly on Windows and downloads every original file bit-for-bit into your chosen folder at full network speed.

### Key Capabilities
- **Direct High-Speed Transfers**: Multi-connection chunked HTTP Range downloads straight into your chosen folder with zero extra subfolders.
- **100% Lossless, No ZIP Splitting**: Transfers exact raw original bytes directly from Google Drive without re-encoding or split `.zip` archives.
- **Persistent Pause & Resume**: Exact byte/chunk state (`.drzippart` + `.d37state`) is saved automatically so closing or pausing resumes cleanly.
- **Smart Deduplication & Filtering**: Detects Drive duplicate copies (`123 (1)`, `Copy of ...`) and compares against files already on your local disk, with filter-safe queue selection.
- **File Type & Status Filters**: Filter instantly by discovered Drive file types or status (`All`, `Existings`, `Active`, `Selected`, `Originals`).
- **Optional FDM Bridge**: Built-in localhost Range server (`FDM: Off / Live`) for passing filtered URLs straight into **Free Download Manager**.
- **Seamless In-App Updates**: Mandatory & feature updates apply directly inside PUNCH while keeping activated single-device keys intact.

---

## Download & Quick Start

1. Download **[PUNCH-Setup.exe (v1.0.9)](https://github.com/alvinmorteunoffcoder/punch/releases/latest/download/PUNCH-Setup.exe)** (or visit **[thepunch.in](https://thepunch.in)**).
2. Paste any public Google Drive folder URL (*"Anyone with the link"*) and click **Scan Drive**.
3. Pick your local **Save Folder** via **Browse...**
4. Optionally run **Filter (Both)** to skip duplicates or files already on disk.
5. Click **Download Here** (or **Copy Links** for FDM).

---

## Licensing & Support

- **Free Trial**: Full-speed 7-day trial with all Pro features unlocked automatically begins on first launch.
- **Single-Device Product Keys**: Each key (`PUNCH-XXXX-XXXX-XXXX`) binds securely to one Windows Device ID (`CW-XXXX-XXXX-XXXX`).
- **Official Website & Plans**: [thepunch.in](https://thepunch.in)
- **Support & Feedback**: [alvinmorteunoff@gmail.com](mailto:alvinmorteunoff@gmail.com)
