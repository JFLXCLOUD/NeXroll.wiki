# NeXroll Wiki

<div align="center">
  <img src="https://github.com/JFLXCLOUD/NeXroll/blob/main/NeXroll/frontend/NeXroll_Logo_WHT.png?raw=true" alt="NeXroll Logo" width="500"/>
  <br>
</div>

---

**NeXroll** is a Windows-ready preroll management system for Plex and Jellyfin with a modern web UI, an optional Windows Service, and a lightweight system tray app. All executables are self‑contained (no Python required on user machines), and a single installer configures everything end‑to‑end.

**Web UI:** http://localhost:9393

---

## Main Features

- **Preroll Management**
  - Upload multiple preroll videos with metadata
  - Automatic thumbnail generation (FFmpeg)
  - Tags and multi‑category assignment with improved multi‑select workflow

- **Categories & Holiday Presets**
  - Organize your library by categories (Default, Halloween, Christmas, etc.)
  - One‑click Holiday Presets initializer creates per‑holiday categories and date ranges
  - Apply a category to Plex as a preroll sequence

- **Scheduling**
  - Flexible schedules with date/time ranges and recurrence
  - Optional fallback category when no schedule is active
  - Real‑time scheduler status

- **UI Enhancements**
  - Sticky top navigation bar for persistent access to Dashboard, Schedules, Categories, Settings, and Plex
  - Pagination for Prerolls: default 20 per page, adjustable up to 50
  - Multi-select with bulk primary category update/move
  - Inline category creation directly from Upload and Edit Preroll
  - Storage usage card on the Dashboard showing total preroll storage used
  - Long preroll title handling so Edit/Delete buttons remain visible in Grid and List views

- **Media Server Integration**
  - Connect via the Connect page with Plex or Jellyfin; one‑server‑at‑a‑time model with clear conflict/none guards
  - **Plex:** Connect via URL/token or Stable Token (persistent); status monitoring and quick Apply‑to‑Plex actions
  - **Jellyfin:** Category Apply/Remove operations with plan summary; no global preroll. 
  - Must have “Local Intros” plugin installed in Jellyfin.

- **Windows Experience**
  - One‑click installer with optional Windows Service and System Tray app
  - "Start with Windows," Firewall rule (TCP 9393), and FFmpeg installation via winget
  - Self‑contained executables (no Python required on user machines)

- **Observability & Storage**
  - Logs under `%ProgramData%\NeXroll\logs`
  - SQLite database storage under `%ProgramData%\NeXroll`

- **API**
  - REST API with interactive docs at http://localhost:9393/docs

## External Mapping and Path Translation (Plex)

NeXroll supports indexing existing preroll directories without moving files and translating paths so Plex always receives Plex‑friendly locations.

- **Map Existing Preroll Folder (No Move)**
  - Settings → "Map Existing Preroll Folder" lets you index an existing local or UNC directory directly.
  - Supports recursive scanning, extension filters, optional thumbnail generation, and tags.
  - Use Dry Run first to preview counts; then Apply to create entries.
  - Files are marked managed=false, which protects them from on‑disk moves/deletes when you edit metadata or change primary category.

- **UNC/local → Plex path mappings**
  - Settings → "UNC/Local → Plex Path Mappings" lets you define prefix pairs:
    - Example (Plex on Windows): `\\NAS\PreRolls → Z:\PreRolls`
    - Example (Plex on Linux): `\\NAS\PreRolls → /mnt/nas/PreRolls`
  - Longest‑prefix wins; on Windows, source matching is case‑insensitive. The separator is inferred from the destination prefix.
  - Translation is applied automatically by both "Apply to Plex" and the Scheduler (shuffle and playlist).
  - Use "Test Translation" to validate outputs before applying categories to Plex.

---

## Quick Links

- [[Installation]]
- [[Getting Started]]
- [[Configuration]]
- [[API Documentation]]
- [[Troubleshooting]]
- [[Docker]]
- [[Building from Source]]
- [[System Tray]]
- [[Windows Service]]

---

## Support

If NeXroll is helpful, consider supporting ongoing development:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/j_b__)

---

## License

MIT. Third‑party components remain under their respective licenses.