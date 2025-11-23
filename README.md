# 995-mastermets

Static frontend for the 995 EVENTS Experience Engine.

This repository contains a single-page static app (`index.html`) that calculates XP and calories.

Quick start:

1. Serve locally:
```bash
python3 -m http.server 8000
```
2. Open `http://127.0.0.1:8000` in your browser.

Notes:
- The app posts to a Google Apps Script (`APPS_SCRIPT_URL`) — configure CORS on that endpoint if you need full read/write functionality.
