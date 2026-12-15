**# # # # Welcome to the SnapStash Wiki# # ## ### # **

**SnapStash** is a lightweight, 100% local Chrome extension (Manifest V3) for capturing temporary, auto-expiring screenshots across websites and pasting them directly into **Gemini**, **ChatGPT**, **Claude**, or any web app—without saving clutter to your PC's `Pictures\Screenshots` or `Downloads` folders.

---

## Why SnapStash?

Most screenshots taken during AI prompting, debugging, or research are only needed for a few minutes. Using Windows Snipping Tool saves every snip permanently to your hard drive unless manually deleted.

SnapStash solves this by keeping screenshots in **ephemeral browser storage (`IndexedDB`)** with automatic expiration timers, a **dockable Side Panel**, and **1-click pasting** straight into web editors.

---

## Core Features

- **Area Snip (`Alt+Shift+S`)**: Drag a selection box over any part of a webpage with live pixel dimensions (`W × H`). Press `Esc` or right-click to cancel.
- **Visible Tab Capture (`Alt+Shift+V`)**: Capture the current viewport in one click or shortcut.
- **1-Click Paste to Page**: Automatically converts your screenshot to lossless PNG and injects it directly into the active prompt box (Gemini, ChatGPT, Claude, etc.) or file upload input.
- **1-Click Copy (`Ctrl+V`)**: Copies lossless PNG to your system clipboard for manual pasting anywhere.
- **Dockable Side Panel**: Keep SnapStash open next to your LLM chat while taking multiple screenshots across other tabs.
- **Auto-Expire Timers**: Choose `5m`, `15m`, `30m`, `1h` (default), `4h`, `24h`, or `Session` (clears on browser restart). A background worker sweeps expired unpinned screenshots every minute.
- **Pin & Extend**: Pin important snips to pause expiration, or click `+15m` to extend a timer.
- **Zero PC Disk Clutter**: Stored locally as compact WebP (`0.92` quality by default) or lossless PNG in browser `IndexedDB`. Optionally export a single snip via **Save to PC** in the preview lightbox.
- **Clipboard & Drop Import**: Press `Ctrl+V`, click **+ Paste**, or drag an image file directly into the tray to stash it temporarily.

---

## Installation (Load Unpacked)

1. Download and extract the latest `.zip` from the **Releases** page.
2. Open `chrome://extensions` in Chrome (or Edge/Brave).
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the extracted folder (the folder containing `manifest.json`).
5. *(Optional)* Pin **SnapStash** to your Chrome toolbar for instant access.

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Alt+Shift+S` | Snip a selected region on the active tab |
| `Alt+Shift+V` | Capture the visible tab |
| `Alt+Shift+X` | Open the SnapStash popup tray |

You can customize these anytime at `chrome://extensions/shortcuts`.

---

## Settings Reference

| Setting | Options | Default |
| --- | --- | --- |
| **Default auto-expire timer** | `5m`, `15m`, `30m`, `1h`, `4h`, `24h`, `Session only` | `1h` |
| **Image storage format** | `WebP (Compact)` / `PNG (Lossless)` | `WebP (Compact)` |
| **Max stored screenshots** | `10`, `25`, `50` (oldest unpinned evicted first) | `25` |
| **Auto-copy after snipping** | On / Off | On |
| **Clear on browser restart** | On / Off | Off |

---

## Privacy & Architecture

- **100% Local**: Screenshots and preferences stay inside your browser (`IndexedDB` and `chrome.storage.local`).
- **Zero Network Calls**: SnapStash never uploads, tracks, or shares any image or browsing data.
- **Restricted Pages**: By Chrome security design, extensions cannot capture internal browser pages (`chrome://`, `edge://`, `chrome-extension://`, `about:`, or the Chrome Web Store).

---

## Troubleshooting

- **Paste to Page didn't insert into a specific site**: SnapStash automatically falls back to copying the PNG to your clipboard—just press `Ctrl+V` in the target input box.
- **Snip Area doesn't open on a tab**: Check that you're on a normal `http://` or `https://` webpage (not a `chrome://` settings tab or Chrome Web Store page), or refresh a tab that was already open before installing the extension.Welcome to the SnapStash wiki!
<img width="1716" height="858" alt="image" src="https://github.com/user-attachments/assets/33ae11d5-f8c3-45f2-881d-a55a5b52a3f5" />

