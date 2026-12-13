[Tiếng Việt](README.md) | **English** | [简体中文](README_ZH.md)

<div align="center">

# ☯️ MediaTool

**Smooth Workflow - Zero Clutter**

<br>

[![Download Latest](https://img.shields.io/github/v/release/lapho111/MediaToolApp?label=Download&style=for-the-badge&color=2ea44f&logo=github&logoColor=white)](https://github.com/lapho111/MediaToolApp/releases/latest)
&nbsp;
![Platform](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)

</div>

---

<div align="center">
  <img src="https://github.com/user-attachments/assets/97f4d653-cfc7-4c91-a27f-e1467ced3eb7" width="720" alt="MediaTool">
</div>

---

### 🍃 Less clutter, more time for what actually matters.

Every object has its place; every task has its way. Yet sometimes, just to get one small thing done, we end up taking the longest route possible.

Open one app to download a video, switch to another to convert the format, then fire up a terminal and type out a handful of commands just to check a few lines of metadata. The tasks themselves aren't hard—the paths are just scattered.

With that in mind, MediaTool was born.

One roof for the tools you reach for every day. Downloading, media processing, inspecting and editing metadata—each job still has its own dedicated engine, without making you hop back and forth between different programs.

No flashy bloat, no trying to do everything under the sun. Keep what's needed, drop what's extra. Keep the interface clean, keep the workflow light—that's enough.

- **Clean** — Multiple tools, one interface. Plenty going on, zero chaos.
- **Minimalist** — No ads, no tedious setup.
- **Practical** — No need to memorize syntax or type commands yourself.
- **Portable** — Extract and run. No installation rituals required.

> *Not trying to be everything. Just doing well what it was built to do.*

---

### 🧰 Tools & What Lies Ahead

Every tool has its own craft; every problem has its own fix.

The interface is built with **Python** and **PySide6**, packaged into a standalone Windows build so you can launch and use it right away—no messy environment setup required.

Currently, MediaTool relies on:

- **Download Media** (yt-dlp): One link or a hundred—it handles them all. Pause when you want, resume when you're ready, cancel and it cleans up every trace behind it. Whether you stay or walk away, the tool never complains. =))))
- **Edit Media** (FFmpeg): Heavy batches or quick single tweaks, no need to torture yourself doing files one by one.
- **ExifTool:** Whatever hides beneath a file's shell, let ExifTool quietly dig it up. Some things aren't visible to the naked eye, which doesn't mean they aren't there. :))))

The road ahead is long, and the toolkit doesn't stop here. Future releases are planned to bring in more utilities, such as:

`gallery-dl` · `aria2c` · `N_m3u8DL-RE` · `libvips` · `MP4Box` · `SoX` · `MediaInfo` ...

Each addition has a clear job to do—having a crowd isn't the point. Keep what proves useful, and leave what isn't needed for another day.

*The road stays open, the work goes on. Keep walking, and you'll get there.*

---

### 🧭 Getting Started

1. Download the latest release from the [Releases page](https://github.com/lapho111/MediaToolApp/releases/latest).
2. Extract the archive, keeping the `.exe` file and the `bin` folder (including `exiftool_files`) in the same directory.
3. Launch the app—and you're good to go.

---

### 🪄 Quick Actions

Open it up and you'll find your workspaces ready—step into whichever fits the job:

- **Download Media** — Paste your links, pick a format, and hit download. Single links or long queues line up and run in order automatically. Dealing with picky sites that require a login? Drop in a `cookies.txt` file and call it a day. Change your mind mid-download? Pausing, resuming, or canceling with full temp cleanup takes a single click—zero fuss.
- **Edit Media** — Drop files in to convert formats, extract audio, or trim down file sizes. Tweak a single file on its own, or apply one preset across an entire batch and let it run in one go without babysitting it.
- **ExifTool** — Drop a file in and every hidden tag inside reveals itself. Editing or wiping metadata clean before sharing takes only seconds.
- **Logs** — Freshly downloaded or exported files don't require digging through folders—push them straight to another workspace to keep the flow unbroken. Whenever the core engines grow outdated, head to **Settings → Advanced** and update them in one click.

---

### ⚠️ A Few Things to Note

- **Windows SmartScreen**: On first launch, Windows may show a warning because the app isn't code-signed. Once you've downloaded from the official release page and verified the file, click **More info → Run anyway** to proceed. There's a small bump at the gate, though that's never a reason to skip checking before stepping through.

- **The `bin` folder**: Don't separate the `.exe` from this folder or move it elsewhere. All essential engines live inside `bin`. Without them, the app has no tools to work with.

- **Download errors**: If a website changes its layout and downloads start failing, try updating `yt-dlp` under **Settings → Advanced** first. Old tools meeting new roads occasionally lose their way.

- **Copyright**: This tool only helps you process media—it does not decide whether you have the right to use it. How you download and use content remains your own responsibility.

### 🤝 Powered By

MediaTool doesn't do everything on its own. Behind this interface sit the open-source projects that have been doing the heavy lifting all along:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — media downloading
- [FFmpeg](https://ffmpeg.org) — conversion & compression
- [ExifTool](https://exiftool.org) — reading & writing metadata

<sub>*Some forge the tools, others connect them together—each plays its part. Sincere thanks to the authors and communities behind these projects.*</sub>

---

<div align="center">

*All methods return to a single root;*<br>
*Flow with effortless action, and all things align.*

┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

<sub>If you find this project helpful, feel free to leave a ⭐ Star. A single star won't reshape the cosmos, yet it gives the author a little extra joy to keep building.</sub>

<br>

[![Facebook](https://img.shields.io/badge/Facebook-Lapho001-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/Lapho001)
&nbsp;&nbsp;
[![Email](https://img.shields.io/badge/Gmail-Lapho0012%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:Lapho0012@gmail.com)

<br>

*Made with simplicity. Built by Lạp Hộ.*

</div>
