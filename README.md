<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,50:A855F7,100:EC4899&height=220&section=header&text=ResearchForge&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=Template-driven%20research%20report%20automation&descSize=20&descAlignY=55&animation=fadeIn" width="100%" />
</div>

<div align="center">

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-required-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![License](https://img.shields.io/badge/License-Unspecified-lightgrey?style=for-the-badge)

</div>

<p align="center"><strong>ResearchForge transforms DOCX/PDF templates and project briefs into structured, evidence-backed research deliverables.</strong></p>

<p align="center">
🚀 <a href="#-quick-start">Quick Start</a> •
📖 <a href="#-architecture">Docs</a> •
🔧 <a href="#-configuration">Config</a> •
🤝 <a href="#-contributing">Contributing</a>
</p>

## ✨ Features

<table>
  <tr>
    <td>🧠</td>
    <td><strong>Automated Research Drafting</strong><br/>Builds sections from user briefs plus public research sources.</td>
  </tr>
  <tr>
    <td>📄</td>
    <td><strong>Template-Aware Document Generation</strong><br/>Produces formatted DOCX output while preserving template structure where possible.</td>
  </tr>
  <tr>
    <td>📊</td>
    <td><strong>Slide + Archive Outputs</strong><br/>Creates PPTX summaries and ZIP exports with generated artifacts and synopsis text.</td>
  </tr>
  <tr>
    <td>⚙️</td>
    <td><strong>Async Backend + Live Frontend Flow</strong><br/>Runs background jobs with status polling, previews, and downloadable outputs.</td>
  </tr>
  <tr>
    <td>🔌</td>
    <td><strong>LLM-Optional Mode</strong><br/>Works without an LLM key, with optional environment-based LLM drafting support.</td>
  </tr>
</table>

## 🏗️ Architecture

```mermaid
graph LR
    A[👤 User Input] --> B[🖥️ Next.js Frontend]
    B --> C[🚀 FastAPI API]
    C --> D[🧪 Background Pipeline]
    D --> E[🌐 Research Sources]
    D --> F[📦 Output Builder]
    F --> G[📄 DOCX + 📊 PPTX + 🗜️ ZIP]

    style A fill:#6C63FF,stroke:#333,color:#fff
    style B fill:#A855F7,stroke:#333,color:#fff
    style C fill:#F59E0B,stroke:#333,color:#fff
    style D fill:#10B981,stroke:#333,color:#fff
    style E fill:#EF4444,stroke:#333,color:#fff
    style F fill:#6C63FF,stroke:#333,color:#fff
    style G fill:#A855F7,stroke:#333,color:#fff
```

## 📦 Prerequisites

| Requirement | Badge |
|---|---|
| Python | ![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white) |
| Node.js | ![Node.js](https://img.shields.io/badge/Node.js-required-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) |
| npm | ![npm](https://img.shields.io/badge/npm-required-CB3837?style=for-the-badge&logo=npm&logoColor=white) |

## 🚀 Quick Start

### 1️⃣ Clone
```bash
git clone https://github.com/IqbalHere/ResearchForge.git
cd ResearchForge
```

### 2️⃣ Backend setup
<details>
<summary>macOS / Linux</summary>

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
</details>

<details>
<summary>Windows (PowerShell)</summary>

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
</details>

### 3️⃣ Frontend setup
<details>
<summary>macOS / Linux</summary>

```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev
```
</details>

<details>
<summary>Windows (PowerShell)</summary>

```powershell
cd frontend
npm install
copy .env.local.example .env.local
npm run dev
```
</details>

### 4️⃣ Open the app
Visit: http://localhost:3000

> [!TIP]
> Keep backend and frontend running in separate terminals for live development.

## 🔧 Configuration

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | ❌ | Enables optional OpenAI-backed drafting when set. |
| `OPENAI_MODEL` | ❌ | Selects the model used for optional LLM drafting. |

> [!NOTE]
> If LLM settings are not provided, ResearchForge still runs using non-LLM processing paths.

## 🛡️ Error Handling

| Scenario | Behavior |
|---|---|
| 🌐 External research source unavailable | Falls back to user brief content and marks missing references clearly. |
| 📄 PDF outline extraction fails | Continues with clean DOCX layout conversion path where possible. |
| 🔐 No LLM key configured | Continues operation without LLM-assisted drafting. |

## 🧰 Development

### Dev commands
```bash
# Backend tests
cd backend
pytest -q

# Frontend production build check
cd frontend
npm run build
```

### Project structure
```text
📦 ResearchForge
├── 📁 backend
│   ├── 📁 app
│   │   ├── 📄 main.py
│   │   ├── 📄 pipeline.py
│   │   └── 📄 store.py
│   ├── 📄 requirements.txt
│   └── ⚙️ pytest.ini
├── 📁 frontend
│   └── 📁 app
│       └── 📄 page.tsx
└── 📄 deep-research-report.md
```

> [!IMPORTANT]
> This repository snapshot currently only includes `README.md`; the structure above reflects the documented project layout.

## 🛠️ Tech Stack

<div align="center">

| Technology | Role |
|---|---|
| <img src="https://img.shields.io/badge/FastAPI-Backend%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white" height="28" /> | Async backend, job orchestration, document pipeline |
| <img src="https://img.shields.io/badge/Next.js-Frontend-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" height="28" /> | UI, uploads, polling, preview, downloads |
| <img src="https://img.shields.io/badge/React-UI%20Components-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" height="28" /> | Frontend component rendering |
| <img src="https://img.shields.io/badge/Crossref%20%7C%20Semantic%20Scholar%20%7C%20OpenAlex-Research%20Sources-7C3AED?style=for-the-badge" height="28" /> | Public research retrieval |

</div>

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

## License

License is currently unspecified. Add a [`LICENSE`](./LICENSE) file to define usage terms.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,50:A855F7,100:EC4899&height=120&section=footer" width="100%" />

Built with ❤️ by [Iqbal](https://github.com/IqbalHere)

[![GitHub stars](https://img.shields.io/github/stars/IqbalHere/ResearchForge?style=social)](https://github.com/IqbalHere/ResearchForge/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/IqbalHere/ResearchForge?style=social)](https://github.com/IqbalHere/ResearchForge/network/members)
[![GitHub issues](https://img.shields.io/github/issues/IqbalHere/ResearchForge?style=social)](https://github.com/IqbalHere/ResearchForge/issues)

⭐ Star this repo if you found it useful! ⭐
</div>
