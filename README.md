# Ginto POS — Offline-First Cafe & Restaurant POS (Portfolio Demo & Releases)

**Version:** `v1.1.0`  
**Live Demo Mode:** Runs 100% in your browser using SQLite WASM (`sql.js` + `jeep-sqlite`) and IndexedDB — no server setup required.

## Highlights
- **Photo-First Counter POS:** Instant tap cards, single clean pricing, Cash / UPI / Split / Swiggy-Zomato channels, Hold & Ready Tokens, Daily Opening Float, and English / Gujarati / Hindi voice announcements.
- **Multilingual UI (EN / GU / HI):** Switch languages live across counter screens, categories, menus, and 58mm / 80mm thermal receipts & KOT slips.
- **Offline Thermal Printing & WhatsApp Receipts:** Built-in ESC/POS `GS v 0` canvas renderer, offline PDF 1.4 receipt generator, and share flows.
- **Smart Menu Upload & Receipt OCR:** Offline PDF/image/text/CSV/JSON menu importer and on-device expense receipt OCR scanner.
- **Owner & Super Admin Showcase:** Daily Z-Reports, Income & Expenses dashboard, Outlet isolation (`HC1` / `HC2`), Feature Flag switchboard, and License management.

## Architecture Summary
- **Frontend:** React, TypeScript, Tailwind CSS v4, Vite (`base: "./"`), Lucide Icons
- **Local Engine:** `@capacitor-community/sqlite` + `jeep-sqlite` + `sql.js` WASM + IndexedDB media cache
- **Demo Isolation:** This public build uses sample cafe data stored strictly inside your local browser (`VITE_DEMO_MODE=true`).

## Try the Interactive Demo (GitHub Pages)
1. Enable **GitHub Pages** on this repository (`Settings → Pages → Deploy from a branch → main / (root)`).
2. Open the published URL and choose any 1-tap demo role:
   - **Counter Staff** (`1111` for HC1, `2222` for HC2)
   - **Cafe Owner** (`9999`)
   - **Super Admin** (`0000`)

> Developed by **Swagat Paadhariya** • Contact: `work.sp1290@gmail.com` • `+91 98988 62306`
