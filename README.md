# MitoProject — Studio Asset & Quota Tracker

A simple web app built with Python, Flask, and MySQL to track projects, media assets, versions, storage usage (GB), and render/AI credits.

## What It Does
- **Track Projects:** Create and manage studio projects or shoots.
- **Track Assets & Versions:** Log raw footage, rendered clips, and 3D/design files, update version tags (`v1`, `v2`, ...), and track workflow status (`Pending`, `Draft`, `Review`, `Approved`, `Exported`).
- **Watch Storage & Credit Limits:** Log storage (GB) and credits used or freed up, set max limits and warning percentages, and see live usage bars.
- **Keep a Usage Log:** View a history of storage and credit changes.

## Folder Structure
- `app.py` — Main web server, database table setup, and routes.
- `connect.py` — MySQL database connection settings.
- 'crud.py' — Function of the app.py

## How to Run Locally
1. Make sure MySQL is running and configure your connection settings in `connect.py` (or via environment variables).
2. Install dependencies:
   ```bash
   pip install flask mysql-connector-python
