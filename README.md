<div align="center">
  <h1>🧠 MindMeld</h1>
  <p><strong>Tiered Orchestration Framework for Automated Synthesis and Deployment of Production-Grade Multi-Agent Systems from Natural Language Specifications</strong></p>

  [![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)](https://fastapi.tiangolo.com/)
  [![React](https://img.shields.io/badge/React-18.0+-61DAFB.svg)](https://reactjs.org/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
</div>

---

## 📖 Overview

**MindMeld** is an advanced AI-driven orchestration framework that automatically designs, implements, validates, and packages production-ready Multi-Agent Systems (MAS) based entirely on natural language specifications. 

Originally developed as an **IEEE Conference Paper Implementation** at PES College of Engineering, Mandya, MindMeld bridges the gap between abstract requirements and executable multi-agent code. It employs a multi-LLM architecture paired with a strict, closed-loop validation engine to ensure the generated code is not only syntactically correct but functionally robust.

## ✨ Features

- **NL-to-System Synthesis:** Convert simple text prompts (e.g., "Build a travel planning system with a flight finder and hotel booker") into complete, interacting multi-agent networks.
- **Three-Tier LLM Orchestration:** Specialized AI agents (**Architect**, **Developer**, **Integrator**) handle distinct phases of the software development lifecycle.
- **Closed-Loop Validation Engine:** Code is not blindly accepted. Every generated agent undergoes AST static analysis and sandboxed dynamic runtime testing (via Pytest) with an automated self-correction loop.
- **Fault-Tolerant Generation:** Incorporates "Structural Extraction Fallback" for resilient JSON parsing, robust prompt engineering to prevent syntax-breaking hallucinations, and smart pass-rate tolerance to prevent single flaky tests from failing an entire build.
- **Interactive Developer Workspace:** A luxurious, dark-themed frontend featuring real-time Server-Sent Events (SSE) streaming logs, an interactive DAG architecture preview, and a split-pane IDE for live code inspection and inline testing.
- **Ready-to-Deploy Artifacts:** Automatically generates `requirements.txt`, `.env.template`, `Dockerfile`, and orchestration scripts, outputting a complete, containerized `.zip` artifact.

## 🏗️ Architecture

MindMeld operates through a strict three-phase pipeline:

```text
User NL Prompt
    ↓
┌─────────────────────────────────────────┐
│  Phase 1: PLANNING (Architect LLM)      │
│  NL → JSON Agent Specification          │
│  Schema validation + DAG check          │
└────────────────┬────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│  Phase 2: GENERATION + VALIDATION       │
│  Developer LLM → Python code per agent  │
│  Static analysis → Sandbox testing      │
│  Self-correction loop (max 3 retries)   │
└────────────────┬────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│  Phase 3: INTEGRATION (Integrator LLM)  │
│  Orchestrator + Dockerfile + README     │
│  requirements.txt + .env.template       │
│  Final artifact: deployable zip         │
└─────────────────────────────────────────┘
```

### 1. Phase 1: Planning
The **Architect LLM** ingests the user's prompt and outputs a structured JSON DAG (Directed Acyclic Graph) detailing the required agents, their roles, required inputs, and expected outputs.

### 2. Phase 2: Generation & Validation
The **Developer LLM** generates actual Python code and Pytest test suites for each agent. The validation engine then runs:
- **Tier 1 (Static):** AST-level checks to prevent `exec()`, `eval()`, malicious imports, and ensure proper syntax.
- **Tier 2 (Runtime):** Code is executed in an isolated sandbox (Docker or subprocess fallback). If tests fail, the LLM receives the runtime stack trace and safely regenerates the code.

### 3. Phase 3: Integration
The **Integrator LLM** connects the validated agents into a functional pipeline, writing a central `orchestrator.py` script, a web UI, and the necessary Docker deployment configurations.

## ⚙️ Installation

### Prerequisites
- Python 3.10+
- Node.js 18+
- Docker (Optional, for strictly isolated sandbox validation)

### 1. Backend Setup
```bash
cd backend
pip install -r requirements.txt
```

### 2. Frontend Setup
```bash
cd frontend-new/mindmeld-orchestrator-main
npm install
```

## 🚀 Usage

MindMeld consists of two parallel services:

### Start the Backend
```bash
cd backend
# Ensure your .env file is configured (see Configuration section)
python -m uvicorn app.main:app --reload --port 8000
```
*Note: On Windows, use the provided `restart_server.ps1` script for a clean environment and automatic cache clearing.*

### Start the Frontend
```bash
cd frontend-new/mindmeld-orchestrator-main
npm run dev
```

Navigate to `http://localhost:8080` (or the port specified by Vite) to access the MindMeld Interactive Workspace. Enter a prompt like *"Create a personalized fitness tracker multi-agent system"* and watch the framework build it in real-time.

## 🛠️ Configuration

Create a `.env` file in the `backend/` directory with your preferred LLM parameters:

```env
# LLM Provider Configuration
LLM_PROVIDER=bedrock
AWS_BEARER_TOKEN_BEDROCK=<your-aws-bedrock-token>
AWS_REGION=us-east-1

# Model Selection
ARCHITECT_MODEL=amazon.nova-pro-v1:0
DEVELOPER_MODEL=amazon.nova-pro-v1:0
INTEGRATOR_MODEL=amazon.nova-pro-v1:0

# Alternatively, fallback models can be configured:
# ARCHITECT_MODEL=moonshotai.kimi-k2.5

# Pipeline Tuning
MAX_RETRIES=3
SANDBOX_TIMEOUT=30
```

## 📚 Examples

**Prompt:** 
> "Build a simple calculator system."

**MindMeld Output Artifact:**
- `agents/input_parser.py` (Validated)
- `agents/adder.py` (Validated)
- `agents/subtractor.py` (Validated)
- `orchestrator.py` (Connects the agents in sequence)
- `web_ui.py` (A local frontend to interact with the MAS)
- `Dockerfile` & `requirements.txt`

The artifact is instantly testable in the browser via the interactive **Preview Pane** or available as a downloadable `.zip` archive.

## 🌐 API Docs

When the backend is running, you can access the interactive Swagger documentation at:
`http://localhost:8000/docs`

**Key Endpoints:**
- `POST /api/build`: Trigger a new multi-agent build pipeline.
- `GET /api/build/{id}/stream`: Real-time SSE stream of the generation process.
- `GET /api/build/{id}/artifact`: Download the generated ZIP artifact.
- `POST /api/build/{id}/preview/start`: Spawns a local preview server for the generated web UI.

## ☁️ Deployment

The `.zip` artifact generated by MindMeld contains everything needed for zero-config deployment.
1. Unzip the artifact.
2. Build the image: `docker build -t my-mas-app .`
3. Run the container: `docker run -p 5000:5000 my-mas-app`

Your custom Multi-Agent System is now live!

## 🤝 Contributing

Contributions are welcome! Please ensure that any prompt engineering modifications are strictly tested against the JSON parser, as LLM boundary hallucinations are the primary cause of pipeline failure.
1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📄 License

This project is licensed under the **MIT License**.

---
**Authors:**
- **Prof. Chetan Kumar V** — Assistant Professor, CSE (AI & ML)
- **Hardik Jain, Pranathi B H, Vikas R P, Srinidhi Prabhu M U** — Student Researchers
- *PES College of Engineering, Mandya, Karnataka, India*
