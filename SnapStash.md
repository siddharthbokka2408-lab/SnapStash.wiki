Welcome to the SnapStash Wiki

**SnapStash** is an ephemeral, 100% local screenshot toolkit designed for developers, students, and daily LLM/agent users. It stores temporary snapshots with automatic expiration timers so your Windows `Pictures\Screenshots` and `Downloads` folders stay clutter-free.

---

## Which Version Should You Use?

| Feature | SnapStash v2 (Windows Desktop) | SnapStash v1 (Chrome Extension) |
| --- | --- | --- |
| **Scope** | System-wide (VS Code, Terminal, CMD, IDEs, PDFs, any browser) | Browser tabs only (Chrome, Edge, Brave) |
| **Default Snip Shortcut** | `Ctrl + Alt + S` | `Alt + Shift + S` |
| **Name on Capture** | Yes, with smart quick tags (`agy-1` → `agy-2`) | Auto-labeled by site domain |
| **Quick Markup** | Blur (redact secrets), Highlight, Box, Pen, Undo (`Ctrl + Z`) | — |
| **Search & Retrieve** | Instant name search (`Ctrl + Alt + X`) + `Enter` to copy | Popup & dockable Side Panel |
| **Retention Timer** | `5 min` to `24 hrs` | `5m`, `15m`, `30m`, `1h`, `4h`, `24h`, `Session` |
| **Storage Cap** | `15` to `50` snips | `10`, `25`, `50` snips |
| **Paste Methods** | Auto-copy (`Ctrl + V`) & drag-and-drop file out | 1-click **Paste to Page** & Copy PNG |

---

## SnapStash v2 — Windows Desktop Toolkit

### Workflow
1. Press **`Ctrl + Alt + S`** anywhere on Windows (keeps `Win + Shift + S` free for permanent Windows Snipping Tool captures).
2. Drag to select any region across any monitor or desktop app (screen freezes instantly so hover tooltips stay visible).
3. *(Optional)* Use **Blur**, **Highlight**, **Box**, or **Pen** right in the preview (`Ctrl + Z` to undo).
4. Type a short name (e.g., `agy-1`, `c-1`, `err-api`) or click a suggested quick tag, then press **`Enter`** to save and copy to your clipboard.
5. Later, press **`Ctrl + Alt + X`**, type part of the name (e.g., `c-1` or `agy`), and press **`Enter`** to copy the top match and jump straight back to your previous app for `Ctrl + V`—or drag any thumbnail directly into an app or browser.

### Installation (v2)
1. Download **`SnapStash-v2.0.0-win-x64.zip`** from **Releases**.
2. Extract the zip and double-click **`SnapStash.exe`** (standalone portable app, no installer required).
3. *(Optional)* Open **Settings** and enable **Start with Windows automatically (quietly in System Tray)** (`--tray`).

### v2 Shortcuts & Settings
- **Snip Screen Region:** `Ctrl + Alt + S` *(presets: `Ctrl+Alt+S`, `Alt+Shift+S`, `Ctrl+Shift+Q`, `F9`)*
- **Open Search Toolkit:** `Ctrl + Alt + X` *(presets: `Ctrl+Alt+X`, `Alt+Shift+X`, `Ctrl+Shift+Space`)*
- **Import Clipboard Image:** `Ctrl + V` inside SnapStash (or click **+ Clipboard**)
- **Retention Timer:** Configurable from `5 min` to `24 hrs` (swept every 30 seconds)
- **Max Snips:** Configurable from `15` to `50` (oldest unpinned snips auto-evicted)
- **Storage Location:** `%LocalAppData%\SnapStash\cache\` (100% local, zero network calls)

---

## SnapStash v1 — Chrome Extension

### Installation (v1)
1. Download and extract **`snapstash-extension.zip`** from the **`v1.0.0`** Release.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the extracted folder (containing `manifest.json`).

### v1 Shortcuts & Features
- **`Alt + Shift + S`:** Snip a selected region on the active browser tab
- **`Alt + Shift + V`:** Capture the visible tab
- **`Alt + Shift + X`:** Open the SnapStash popup tray
- **Dockable Side Panel:** Keep SnapStash open beside Gemini, ChatGPT, or Claude while snipping across other tabs
- **1-Click Paste to Page:** Injects PNG directly into prompt boxes or file upload inputs

---

## Privacy & Troubleshooting

- **100% Local & Private:** Neither v1 nor v2 makes any network requests or uploads any screenshots.
- **Blurring Sensitive Info (v2):** Use the **Blur** tool before saving to pixelate API keys, tokens, or emails before pasting into LLMs.
- **Hotkey Conflict (v2):** If another app already uses `Ctrl + Alt + S`, open **Settings** in SnapStash and pick `Alt + Shift + S`, `Ctrl + Shift + Q`, or `F9`.
- **Restricted Pages (v1):** Chrome blocks browser extensions from capturing `chrome://`, `edge://`, `about:`, or Chrome Web Store pages (use **SnapStash v2 Desktop** to capture anything on screen).
<img width="592" height="801" alt="image" src="https://github.com/user-attachments/assets/279a9a08-8848-4087-b18e-7b4926300a72" />

