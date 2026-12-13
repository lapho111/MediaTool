[Tiếng Việt](README.md) | [English](README_EN.md) | **简体中文**

<div align="center">

# ☯️ MediaTool

**顺手操作 · 拒绝繁琐**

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

### 🍃 少一点繁琐，多一点时间做值得的事。

物有其用，事有其法。可有时候，仅仅为了完成一件小事，我们却不得不兜好大一个圈子。

想下载视频就得打开这个软件，想转个格式又得去找另一个工具。等到需要看几行元数据（Metadata）时，还得呼出终端，再敲上好几行命令。事情本身并不难，只是路子太分散了。

念及于此，MediaTool 便诞生了。

一个让常用工具同处一檐之下的地方。下载、处理媒体、查看与编辑元数据——每件事依然交由专门的引擎负责，却再也不用在不同应用之间来回折腾。

不搞花里胡哨的堆砌，也不贪心包揽力所不及的功能。该留的留下，多余的舍去。界面清爽一分，操作轻快一分，这就够了。

- **整洁** — 多种工具，一个界面。多而不乱。
- **极简** — 没有广告，没有繁琐的配置。
- **顺手** — 无需死记语法，也不用自己敲命令。
- **便携（Portable）** — 解压即用，省去一切安装仪式。

> *不求成为万能神器，只求把分内之事做到恰到好处。*

---

### 🧰 工具与未完待续

每件工具各有所长，每桩事体各有解法。

界面基于 **Python** 与 **PySide6** 构建，打包为 Windows 独立运行版本，打开即用，无需折腾任何运行环境。

目前，MediaTool 集成了以下核心工具：

- **Download Media** (yt-dlp)：一条链接能下，上百条链接也扛得住。想停就停，想续就续，一旦取消便清理得干干净净，绝不留恋残余。主人是去是留，工具全无意见。=))))
- **Edit Media** (FFmpeg)：活多就批量干，活少就单个调，没必要一个文件一个文件地折磨自己。
- **ExifTool**：藏在文件外壳底下的秘密，就交给 ExifTool 慢慢挖掘吧。有些东西肉眼看不见，但不代表它们不存在。:))))

前路尚长，工具也远不止于此。在后续版本中，项目计划继续拓展更多实用组件，例如：

`gallery-dl` · `aria2c` · `N_m3u8DL-RE` · `libvips` · `MP4Box` · `SoX` · `MediaInfo` ...

每添一样都各有其用，并非人多势众才叫好。遇上趁手的便留下，暂不需要的便从容以待。

*路还开着，事还长着，走下去自然会到。*

---

### 🧭 开始使用

1. 前往 [Releases 页面](https://github.com/lapho111/MediaToolApp/releases/latest) 下载最新版本。
2. 解压压缩包，将 `.exe` 文件与 `bin` 文件夹（包含 `exiftool_files`）保持在同一目录下。
3. 双击运行程序，大功告成。

---

### 🪄 快速上手

打开界面便是几个清晰的工作区，顺哪手便进哪一间：

- **Download Media** — 粘贴链接，选好格式，点击下载即可。单条链接或是长长一串列表，都会自动排队依次执行。遇到需要登录的挑剔网站，塞进一份 `cookies.txt` 就能省心搞定。下载中途改了主意？暂停、继续或取消并清空临时垃圾，点一下就完事，毫不拖泥带水。
- **Edit Media** — 把文件拖进来就能转换格式、提取音频或压缩体积。单个文件可单独微调，成批文件则统一套用一套配置一键跑完，省得守在屏幕前干等。
- **ExifTool** — 文件往里一放，隐藏在内部的各种信息自动原形毕露。分享前想修改信息或抹除痕迹，不过几秒钟的事。
- **日志（Logs）** — 刚下载或刚导出的文件无需翻文件夹苦找，直接推送到其他工作区继续处理，一气呵成。等到哪天核心组件版本旧了，前往 **设置 → 高级** 点一下更新，便又焕然一新。

---

### ⚠️ 几点留意

- **Windows SmartScreen**：首次启动时，由于程序未进行数字签名，Windows 可能会弹出安全提示。确认是从官方发布页下载并核验无误后，点击 **更多信息 (More info) → 仍要运行 (Run anyway)** 即可继续。入门处虽有一道小坎，但切莫因此忘了核对再迈步。

- **`bin` 文件夹**：切勿将 `.exe` 单独抽离或移动到别处。所有核心工具都存放在这个文件夹里，少了它们，程序也只能束手无策，巧妇难为无米之炊。

- **媒体下载报错**：若因目标网站改版导致下载失败，请先前往 **设置 → 高级** 尝试更新 `yt-dlp`。旧工具遇上新路子，偶尔迷路也是常事。

- **版权声明**：本工具仅辅助处理媒体文件，并不决定内容本身是否具备使用授权。如何下载与使用相关内容，需由使用者自行承担责任。

### 🤝 幕后功臣

MediaTool 并非独自包办一切。在这层界面背后，是这些早已默默扛起大梁的开源项目：

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — 媒体下载
- [FFmpeg](https://ffmpeg.org) — 格式转换与压缩
- [ExifTool](https://exiftool.org) — 元数据读写

<sub>*有人铸造工具，有人将其串联，各司其职。谨向打造出这些项目的作者与开源社区致以诚挚谢意。*</sub>

---

<div align="center">

*万法归原成一脉，*<br>
*顺流无为万事通。*

┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

<sub>如果觉得这个项目还有点用处，道友不妨点亮一颗 ⭐ Star。一颗星星虽不足以扭转乾坤，却足以让作者多几分继续折腾的乐趣。</sub>

<br>

[![Facebook](https://img.shields.io/badge/Facebook-Lapho001-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/Lapho001)
&nbsp;&nbsp;
[![Email](https://img.shields.io/badge/Gmail-Lapho0012%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:Lapho0012@gmail.com)

<br>

*Made with simplicity. Built by Lạp Hộ.*

</div>
