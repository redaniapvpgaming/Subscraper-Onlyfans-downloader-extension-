# SubScraper — OnlyFans Downloader Extension

Download the photos and videos that are already available in your OnlyFans account: a download button on every post, full per-creator backup, and Widevine DRM support. Everything runs locally in your browser — no accounts, no telemetry.

## Screenshots

| Download button on a post | Chat gallery |
|---|---|
| ![Download button](docs/post-button.svg) | ![Chat gallery](docs/gallery.svg) |

![Creator picker](docs/creator-picker.svg)

## Features

- **Download button everywhere** — posts, messages, chat gallery, profile grid and Purchased, with a per-item menu.
- **Full creator backup** — download everything your account can access, organized by creator and section, with a persistent history so already-downloaded media is skipped on the next run.
- **DRM support** — Widevine-protected videos are decrypted and muxed locally into a single MP4.
- **Chosen folder (Chrome/Edge)** — pick a destination folder and backups write straight to it; otherwise files go to your Downloads folder.
- **History & previews** — see what you already have, filter by date, and re-download on demand.
- **Local only** — your session never leaves your browser. The extension only downloads content your account can already view; it does not unlock anything.

## Install (Chrome / Edge)

1. Download the `.zip` from the [Releases](../../releases) page and unzip it into a folder you will not move or delete.
2. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.
4. Open OnlyFans logged in — the download button appears on every post.

To update, replace the files in that folder and click **Reload** on the extension card. Do not delete the folder: Chrome loads the extension from there.

## Notes

- Desktop Chrome/Edge only — Chrome for Android does not support extensions.
- A Firefox build is also available.
