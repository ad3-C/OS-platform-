# OS-platform | Full-Stack Revenue & Equity Engine

A production-ready, real-time full-stack application for tracking multi-platform revenue, managing settlements, calculating equity/IPO growth with dividend reinvestment, and enabling boundary-free offline content publishing.

## Tech Stack
- **Frontend**: HTML5, Tailwind CSS, Chart.js, Vanilla JS (Fetch API)
- **Backend**: Python, FastAPI, Uvicorn, SQLAlchemy (SQLite)
- **Deployment**: GitHub, GitHub Codespaces, Render

## Quick Start (Local)
1. `python3 -m venv venv`
2. `source venv/bin/activate` (or `venv\Scripts\activate` on Windows)
3. `pip install -r requirements.txt`
4. `python3 main.py`
5. Open `index.html` in your browser or serve it via `python3 -m http.server 8000`.

## Features
- Real-time revenue dashboard with live API polling.
- Settlement tracking with `payment.me` integration.
- Compound interest & dividend reinvestment calculator.
- Offline manifest generation (JSON) for boundary-free access.
- Admin 2FA simulation.
