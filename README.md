# Zaycho Android App (`https://zaycho.shop`)

Production-ready Android Kotlin WebView wrapper app for **Zaycho** (`https://zaycho.shop`) with native UX, offline caching, Burmese/English VPN & connection fallback screen, external app deep links, and file upload/download support.

## Features
- **Native UI & UX**: Fullscreen app experience without browser bars, splash screen overlay, matched status bar color, top linear progress bar, pull-to-refresh (only at top scroll position), disabled zoom/long-press text selection, and double-back to exit.
- **Smart Offline Caching**: Automatically switches between `LOAD_DEFAULT` (online) and `LOAD_CACHE_ELSE_NETWORK` (offline) with DOM Storage, Database, and Service Worker caching enabled.
- **Custom VPN & Error Screen**: Intercepts network errors, SSL/DNS blocks, and 12-second timeouts to show a custom Burmese & English VPN prompt with **Retry** and **View Offline Cache** actions.
- **External Schemes & File Handling**: Routes `tel:`, `mailto:`, `viber://`, `tg://`, `fb://`, `m.me`, and Google Maps links to native apps; supports Camera + Gallery uploads and `DownloadManager` receipt downloads.
- **GitHub Actions CI**: Includes `.github/workflows/build-apk.yml` to automatically build a debug APK whenever you push to `main`.

## How to Build on GitHub
1. Create a new repository on GitHub and upload all files from this ZIP.
2. Open the **Actions** tab in your GitHub repository.
3. Run the **Build Android APK** workflow (or push a commit to `main`).
4. Download the compiled `app-debug.apk` from the workflow **Artifacts** section.
