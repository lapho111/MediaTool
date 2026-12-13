# Changelog

All notable changes to **MediaTool** are documented in this file (newest first).

## [v2.0.1] - 2026-12-13

### Added
- **Multi-language Support:** Built-in support for **Vietnamese**, **English**, and **Chinese (中文)**, along with external `.json` language pack import and template export in **Settings**.
- **In-App Updater:** Check for, download, and install new application releases directly from **Settings** with automatic rollback protection.
- **Version Tracking:** Added current version status and release highlights inside the **About** tab.

### Fixed & Improved
- **About Page Redesign:** Rebuilt the **About** layout with clearer feature descriptions, usage guidelines, and direct contact links.
- **ExifTool UI & Feedback:** Refined metadata tag display and added active loading indicators while reading and parsing tags.
- **Lighter Distribution Package:** Replaced the full FFmpeg suite with the **FFmpeg essentials** build (removing unused `ffplay.exe`), significantly reducing download size while preserving all media processing features.

## [v1.0.1] - 2026-12-12

### Fixed & Improved
- Fixed an issue with **ExifTool** when handling metadata.
- Adjusted the layout/UI in **Download Media**.
- Adjusted the **Start**, **Stop**, and **Pause** buttons.
- Bundled the latest versions of **yt-dlp**, **FFmpeg**, and **ExifTool** available at release time.

## [v1.0.0] - 2026-12-12

### Added
- Official initial release of **MediaTool** as a portable Windows application.
- Core media features powered by **yt-dlp** (media downloading), **FFmpeg** (media processing/conversion), and **ExifTool** (metadata reading/editing).
- Bundled the latest versions of **yt-dlp**, **FFmpeg**, and **ExifTool** available at release time.
