# Ginto POS v1.1.7 — Complete & Live (Landing Page + Web + Android Capacitor + Self-Hosted OTA)

> **Status:** Complete & Live (Public Product Landing Page at https://ginto.dzicardz.com/, Multi-Tenant POS App, Hostinger Cloud Sync & 30-Day `/b/` Links, Google Drive Backup & Photo Storage, and Android Capacitor APK + Self-Hosted OTA).

- **Live Website & App:** https://ginto.dzicardz.com/ (`?view=login` for Shop PIN Login, `/admin/` for Master Admin)
- **Live Interactive Demo (Portfolio):** https://molt5678-create.github.io/ginto-pos-releases/
- **Public Portfolio Demo & Releases Repo:** https://github.com/molt5678-create/ginto-pos-releases

## Core Platform Capabilities
- **Offline-First Multi-Outlet POS:** SQLite + IndexedDB storage with isolated branch pricing (`Branch 1` / `Branch 2` in demo), single-price photo-first menu cards, split-photo combo cards, multi-select delete & 1-click menu reset (preserving bills).
- **3-Language Instant Switcher (`EN | ગુ | हिं`):** Live UI & 58mm/80mm thermal receipt rendering in English, Gujarati, and Hindi.
- **Billing, Thermal Print & WhatsApp PDF Share:** Fast 2–3 click checkout, Cash / UPI / Split / Aggregator quick-log, ESC/POS bitmap printing, offline PDF 1.4 slips, and expiring `/b/<token>` bill links.
- **Expenses, OCR & Daily Audit / Z-Report:** Receipt photo OCR scanning with candidate chips, Cash-in-Hand shift reconciliation + selfies, Owner-PIN void guard, and downloadable PDF/CSV reports.
- **Google Drive Isolation & Security:** Scoped `drive.file` folder storage (`gintopos/assets/` & `gintopos/backups/`), single 4-digit PIN keypad login + first-time forced PIN change, server-backed Business Setup completion, Master Super Admin portal (`/admin/`), and self-hosted `version.json` OTA updates.
- **Android Capacitor (`com.gintopos.app`):** Dedicated cafe-only `dist-apk/` build (excluding `/admin/`), hardware Back confirmation, Chrome Custom Tabs external links, `@capgo/capacitor-updater` v8 OTA updates, and conditional release keystore signing.

## Quick Commands
```bash
npm install
npm run dev          # Local development server
npm run build        # Production web + /admin/ (dist/)
npm run build:demo   # Static browser portfolio demo (dist-demo/)
npm run build:ota    # Cafe-only OTA zip bundle + SHA-256 checksum (ota-out/)
npm run cap:sync     # Cafe-only Android bundle (dist-apk/) + Capacitor sync
```

## Documentation
- [Architecture](docs/ARCHITECTURE.md)
- [Database Schema](docs/DATABASE.md)
- [Roles & Permissions](docs/PERMISSIONS.md)
- [Setup Guide](docs/SETUP.md)
- [How to Release Updates](HOW_TO_UPDATE.md)
