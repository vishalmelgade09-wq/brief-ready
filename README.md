# BriefReady

Paste a client request. BriefReady (Gemini AI + a FastAPI server) separates what the client **gave** from what is **unclear** and **missing**, quotes the exact words as evidence, suggests extra features (clearly marked *not confirmed*), and drafts a project brief, checklist and client questions.

Website and API run together from **one address: http://localhost:8000** (not 3000, not 5173). If you see a Next.js page, you are looking at a different program; close it and use the address above.

## Start it on Windows (3 steps)
1. Install **Python 3.10 or newer** from https://www.python.org/downloads/ (tick **"Add python.exe to PATH"**).
2. Unzip this folder anywhere, then **double-click `start_briefready.bat`**.
   The first run creates a private environment and installs packages (1-2 minutes, needs internet).
3. When asked, **paste your Gemini API key** (free key: https://aistudio.google.com/apikey) and press Enter. Press Enter alone to try **demo mode** (rule-based, not real AI). Your browser opens at http://localhost:8000.

Stop it by closing the window or pressing Ctrl+C. Next time just double-click the .bat again.

## Where the Gemini key lives (secure)
- It is stored only in `backend\.env` (created for you, never sent to the browser, never logged), or in a Windows environment variable named `GEMINI_API_KEY`.
- Do not share or upload `backend\.env`. The key is not in any file that the website serves.
- To change it later, open `backend\.env` in Notepad and edit the `GEMINI_API_KEY=` line.
- The top of the Analyse page shows which mode is active: "Gemini" or "DEMO MODE".

## Mac / Linux
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r backend/requirements.txt
python run_dev.py
```

## Troubleshooting
| Problem | Fix |
|---|---|
| "Python was not found" | Install Python 3.10+ and tick "Add python.exe to PATH", then run the .bat again. |
| Shows a Next.js / other page | Use http://localhost:8000 (the .bat prints the exact address; it picks 8001+ if 8000 is busy). |
| "DEMO MODE" shown | No Gemini key yet. Put it in `backend\.env` (`GEMINI_API_KEY=...`) and restart. |
| "model isn't available to your key" | Open a terminal in `backend`, activate `..\.venv\Scripts\activate`, run `python -m scripts.list_models`, and put one listed name in `GEMINI_MODEL=` in `backend\.env`. |
| "AI key was rejected" | The key is wrong or disabled. Create a new one in Google AI Studio. |
| "Too many requests" | Limit is 10 analyses per minute. Wait a moment. |
| Packages fail to install | Check internet/proxy, then delete the `.venv` folder and double-click the .bat again. |

## Project layout
```
start_briefready.bat   Windows launcher
run_dev.py             cross-platform launcher (picks a free port, checks the server, opens the browser)
frontend/              the website (index.html, config.js)
backend/               FastAPI app, Gemini integration, tests (see backend/README.md)
```

## Tests
```
.venv\Scripts\activate          (Windows)   |   source .venv/bin/activate
pip install -r backend/requirements-dev.txt
cd backend && pytest
```
