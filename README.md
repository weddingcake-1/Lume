# Lume

> **A Dynamic Island for Windows 10/11 built with PyQt6** — a smooth, liquid top-edge island with media controls, live window previews, weather, notifications, an AI assistant, and speech-to-text notes.

---

## Quick Start

### Option 1: Ready-to-use `.exe` (Recommended)

1. Go to the **Releases** page on GitHub.
2. Download the latest `Lume.exe`.
3. Run it — no Python or manual package installation required.

> **Note:** On first launch, Windows SmartScreen may show a warning for an unsigned executable. Click **More info → Run anyway**.

---

## Features

* **Liquid Physics & Styling**
  * Spring-based animations (`Spring`), top-edge docking, corner flares, jelly wobble, and a detachable `−` hide pill
  * Adaptive accents extracted from album art, custom colors, HSV hue slider, background presets, and adjustable opacity, glow, and shadow
  * Compact pill mode (with tray/hotkey hide) and track-change peek banners
* **Media Controls (SMTC + WASAPI Fallback)**
  * Browser, Spotify, and system player integration via Windows SMTC with cover art, seeking, and source cycling
  * Fallback via `pycaw` for players that do not expose track metadata to Windows
* **Live Window Previews**
  * Grid of open windows with background `PrintWindow` capture and pagination
  * Hover actions: maximize, restore, minimize, `F11` fullscreen, and close
* **Weather**
  * Current conditions and a 4-day forecast (Open-Meteo) with animated vector icons and city search (IP auto-detect + recents)
* **Windows Notifications**
  * Toast capture (with custom icons for Telegram, Discord, and more), unread badge, history, filtering, and notification center clearing
* **AI Chat (Gemini & Groq)**
  * Provider switching, Windows DPAPI key encryption, chat history, Markdown/code rendering, and one-click copy
  * Voice prompts with level metering and screen analysis (`Ctrl+Alt+S`, via Gemini)
* **Notes & Speech-to-Text**
  * Record PC audio (loopback) or microphone directly into a note with a live transcription tail
  * Offline word-by-word mode via **Vosk** (auto-downloads ~50 MB model) with a Google / Gemini fallback
* **Settings & Autostart**
  * Built-in settings panel (appearance, color, behavior), persistence in `%APPDATA%\Lume\settings.json`, `HKCU` autostart, and customizable hotkeys[cite: 1]

---

## Hotkeys

All shortcuts can be customized in Settings (the gear icon inside the expanded island or the tray menu)[cite: 1]:

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Alt+Space` | Show / expand / close the island |
| `Ctrl+Alt+←` / `→` | Switch tab |
| `Ctrl+Alt+1`..`6` | Media / Windows / Weather / Notifications / AI / Notes |
| `Ctrl+Alt+A` | Open AI and focus the input |
| `Ctrl+Alt+V` | Voice prompt to AI (press again to stop) |
| `Ctrl+Alt+S` | Ask AI about what is on screen |
| `Ctrl+Alt+N` | Notes: start / stop recording audio to text |
| `Ctrl+Alt+F` | Maximize / restore the active window |
| `Ctrl+Alt+C` | Clear notifications[cite: 1] |

> **Hiding:** Click `−` next to the island or inside the open panel. Bring it back with `Ctrl+Alt+Space` or the **Lume** tray icon[cite: 1].

---
