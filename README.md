<div align="center">
  <img width="100%" alt="Lume Greeting Banner" src="https://github.com/user-attachments/assets/3cd70dd8-4519-4427-a02f-5eaff42ff261" />
  <br /><br />
  <img width="140" height="140" alt="Lume Logo" src="https://github.com/user-attachments/assets/6fd2b82a-aa87-40f6-a16d-f83ffd701003" />
  <h1>Lume</h1>
  <p><strong>A Dynamic Island for Windows 10/11 built with PyQt6</strong></p>
  <p>A smooth, liquid top-edge island with media controls, live window previews, weather, notifications, an AI assistant, and speech-to-text notes.</p>
  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/Built%20with-PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt6" />
    <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20Groq-6E82FF?style=flat-square" alt="AI" />
    <img src="https://img.shields.io/badge/STT-Vosk%20Offline-FF6B6B?style=flat-square" alt="Vosk" />
  </p>
</div>

---

## Screenshots

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <strong>Home Dashboard</strong><br /><br />
      <img width="100%" alt="Lume Home Dashboard" src="https://github.com/user-attachments/assets/6bc2515f-6dbb-43eb-9a2a-49051ebed26a" />
    </td>
    <td width="50%" align="center">
      <strong>AI Assistant</strong><br /><br />
      <img width="100%" alt="Lume AI Assistant" src="https://github.com/user-attachments/assets/bdd01f12-a3ee-4033-a056-4b747641ad96" />
    </td>
  </tr>
</table>

<p align="center">
  <em>Welcome Banner</em><br /><br />
  <img width="85%" alt="Lume Welcome State" src="https://github.com/user-attachments/assets/7c272afe-2c72-4fbb-a842-e9548c088c6c" />
</p>

---

## Download & Run

1. Go to the **Releases** page (or the repository files if `Lume.exe` is attached directly).
2. Download **`Lume.exe`**.
3. Run it — **no Python or dependencies required**.

> **SmartScreen note:** On first launch, Windows may warn about an unsigned executable. Click **More info → Run anyway**.

---

## Features

- **Liquid Physics & Styling**
  - Spring-based animations (`Spring`), top-edge docking, corner flares, jelly wobble, and a detachable `−` hide pill
  - Adaptive accents extracted from album art, custom colors, HSV hue slider, background presets, and adjustable opacity, glow, and shadow
  - Compact pill mode (with tray/hotkey hide) and track-change peek banners
- **Media Controls (SMTC + WASAPI Fallback)**
  - Browser, Spotify, and system player integration via Windows SMTC with cover art, seeking, and source cycling
  - Fallback for players that do not expose track metadata to Windows
- **Live Window Previews**
  - Grid of open windows with background capture and pagination
  - Hover actions: maximize, restore, minimize, `F11` fullscreen, and close
- **Weather**
  - Current conditions and a 4-day forecast (Open-Meteo) with animated vector icons and city search (IP auto-detect + recents)
- **Windows Notifications**
  - Toast capture (with custom icons for Telegram, Discord, and more), unread badge, history, filtering, and notification center clearing
- **AI Chat (Gemini & Groq)**
  - Provider switching, Windows DPAPI key encryption, chat history, Markdown/code rendering, and one-click copy
  - Voice prompts with level metering and screen analysis (`Ctrl+Alt+S`, via Gemini)
- **Notes & Speech-to-Text**
  - Record PC audio (loopback) or microphone directly into a note with a live transcription tail
  - Offline word-by-word mode via **Vosk** (auto-downloads ~50 MB model) with a cloud fallback
- **Settings & Autostart**
  - Built-in settings panel (appearance, color, behavior), persistence in `%APPDATA%\Lume\settings.json`, Windows autostart, and customizable hotkeys

---

## Hotkeys

All shortcuts can be customized in **Settings** (the gear icon inside the expanded island or the tray menu):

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
| `Ctrl+Alt+C` | Clear notifications |

> **Hiding:** Click `−` next to the island or inside the open panel. Bring it back with `Ctrl+Alt+Space` or the **Lume** tray icon.

---

## Data Storage

Config and history files are stored under `%APPDATA%\Lume\`:

- `settings.json` — appearance, behavior, hotkeys, and recent cities
- `ai_history.json` — chat history and DPAPI-encrypted keys
- `notes.json` — notes and selected audio source
- `models/` — downloaded speech models

---

## AI & Privacy Notes

- **Gemini** (Google AI Studio) and **Groq** keys are entered manually and encrypted with **Windows DPAPI** tied to your Windows account.
- Local speech recognition runs on-device after model download; cloud recognition or screen captures are sent only to the selected provider.
