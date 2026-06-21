# ResearchForge

ResearchForge turns a DOCX or PDF template plus a short project brief into a formatted research report (DOCX), a slide summary (PPTX), and a ZIP export containing generated artifacts and a plain-text synopsis.

Why this project exists
- Automate formatting and assembly of research reports from templates
- Combine retrieved public research with user briefs to produce evidence-backed sections
- Keep the app usable without an LLM key; optionally enable LLM-assisted drafting via environment variables

Key features
- FastAPI backend with background job processing, upload validation, section drafting, DOCX generation, PPTX summary, and ZIP export
- Next.js frontend for template upload, project inputs, live job status polling, previewing sources and sections, and downloads
- External research via Crossref, Semantic Scholar, and OpenAlex (no embedded API keys)

Repository layout

- `backend/` — FastAPI application, business logic, services, and tests
	- `app/` — backend package: `main.py`, `pipeline.py`, `store.py`, agents, services
	- `requirements.txt` — Python dependencies
	- `pytest.ini` — test configuration
- `frontend/` — Next.js React application and UI components
- `deep-research-report.md` — example or notes document

Quick start (development)

1) Backend (Windows PowerShell)

```powershell
cd backend
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

2) Frontend

```powershell
cd frontend
npm install
copy .env.local.example .env.local
npm run dev
```

Open the UI at: http://localhost:3000

Optional: enable LLM-backed drafting

Edit `backend/.env` and set your provider key and model (example for OpenAI):

```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4.1-mini
```

Verification / tests

Run backend tests (recommended inside the virtual environment):

```powershell
cd backend
.\\.venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
pytest -q
```

Build the frontend to verify production build:

```powershell
cd frontend
npm install
npm run build
```

Developer notes
- DOCX templates are used as base documents so headers, footers, margins, and styles are preserved as much as `python-docx` allows.
- PDF templates are parsed to extract an outline when possible, then converted to DOCX using a clean report layout.
- When external research sources are unreachable, the system falls back to the user's brief and marks missing references clearly.

Contributing

Contributions are welcome. Suggested workflow:

1. Fork the repository and create a feature branch
2. Add tests for new behavior (backend tests under `tests/`)
3. Open a pull request with a clear description of the change

Useful links
- Backend entry: `backend/app/main.py`
- Pipeline and orchestration: `backend/app/pipeline.py`
- Services: `backend/app/services/`
- Frontend entry: `frontend/app/page.tsx`

License

Add a license file (e.g., `LICENSE`) to indicate how this project may be used. If you want, I can add an MIT license file for you.

Need me to push this repo to GitHub?
- I can commit these changes locally now and help push to a new GitHub repo if you provide the remote URL or let me create a repo for you. Tell me how you'd like to proceed.

