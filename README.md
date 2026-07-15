# 🏭 Cummins ZeroScale — AIOps Self-Healing Platform

> **Hackathon Project** · 2nd Runners Up at Cummins Software Hackathon 2026  
> Automatically detects, diagnoses, and repairs infrastructure and application incidents — closing the loop from alert to merged PR without human intervention.

---

## 🧠 The Big Idea

Traditional monitoring tools raise alerts and page engineers. **ZeroScale closes the loop entirely**: a continuous poller watches live cluster metrics, an AI pipeline triages each incident, an autonomous worker applies the fix, and the result lands as a reviewed GitHub Pull Request — all within minutes, 24/7.

```mermaid
flowchart LR
    KC["☸️ Kubernetes Cluster\n(live metrics)"]
    PL["📡 Log Poller\n(poller_job.py)"]
    AI["🧠 AI Self-Healing Pipeline\n(LangGraph + Claude 3.5)"]
    AW["🔧 Aider Worker\n(code edit → GitHub PR)"]
    DB["🗄️ Dashboard\n(Next.js)"]

    KC -->|writes logs| PL
    PL -->|anomaly detected| AI
    AI -->|AI-generated fix instruction| AW
    AW -->|PR URL + timeline| DB
```

---

## 📁 Repository Structure

```
Cummins-ZeroScale/
├── services/
│   └── cummins-ai-pipeline/     ⭐ Core AI engine (LangGraph + FastAPI)
│       ├── api_server.py          FastAPI triage gateway
│       ├── poller_job.py          MongoDB log poller & anomaly detector
│       ├── workflow.py            LangGraph state-machine definition
│       ├── nodes.py               All graph node implementations
│       ├── graph_state.py         Typed state schema (IncidentState)
│       ├── tracker.py             MongoDB issue tracker
│       └── aider_worker_service.py  Sandboxed code-editing worker
│
├── apps/
│   ├── Cummins-Software-hackathon-app/   Node.js backend + React frontend
│   │   ├── backend/                Express API (MongoDB)
│   │   └── frontend/               React.js frontend
│   └── cummins-dashboard/          Next.js ops dashboard
│
└── infra/
    └── Cummins-Software-hackathon-k8s/  Kubernetes manifests
        ├── deployment.yaml          Backend + Frontend deployments
        ├── service.yaml             NodePort services
        └── secret.yaml              MONGO_URI secret
```

---

## ⭐ AI Pipeline — LangGraph Workflow

> See [`services/cummins-ai-pipeline/README.md`](services/cummins-ai-pipeline/README.md) for the full breakdown.

```mermaid
flowchart TD
    START([🚀 START]) --> ATL

    ATL["🔍 Assess_Threat_Level\nDoS circuit-breaker check"]
    ATL --> DOS_R{dos_router}

    DOS_R -->|is_dos = true| TDP
    DOS_R -->|is_dos = false| AF

    TDP["🚨 Trigger_DoS_Placeholder\nHalt pipeline, log attacker IPs"]
    TDP --> END1([END])

    AF["🧪 Assess_Feasibility\nClassify anomaly type"]
    AF --> FEAS_R{feasibility_router}

    FEAS_R -->|solvable| DAP
    FEAS_R -->|not_solvable| HTS1

    DAP["🧠 Draft_Aider_Prompt\nClaude 3.5 Sonnet → JSON fix plan"]
    DAP --> EAW

    EAW["⚙️ Execute_Aider_Worker\nAider edits repo, opens GitHub PR"]
    EAW --> EW

    EW["🔎 Evaluate_Work\nInspect output for success signals"]
    EW --> EVAL_R{evaluation_router}

    EVAL_R -->|resolved| FPR
    EVAL_R -->|handoff| HTS2

    FPR["✅ Finalize_PR\nLog PR URL, mark resolved"]
    FPR --> END2([END])

    HTS1["📮 Handoff_To_SDE\nCreate Jira ticket + send email"]
    HTS2["📮 Handoff_To_SDE\nCreate Jira ticket + send email"]
    HTS1 --> END3([END])
    HTS2 --> END4([END])

    style START fill:#22c55e,color:#fff
    style END1 fill:#ef4444,color:#fff
    style END2 fill:#22c55e,color:#fff
    style END3 fill:#f59e0b,color:#fff
    style END4 fill:#f59e0b,color:#fff
    style TDP fill:#ef4444,color:#fff
    style DAP fill:#6366f1,color:#fff
    style EAW fill:#6366f1,color:#fff
```

### Key Design Decisions

| Decision | Rationale |
|---|---|
| **DoS Circuit Breaker** | Prevents AI from wasting cycles "fixing" traffic floods; halts immediately if `is_dos_attack=True` |
| **Feasibility Gate** | Unknown anomaly types skip AI entirely and page a human — avoids hallucinated fixes |
| **Claude 3.5 Sonnet** | Low temperature (0.1), structured JSON output, forced guardrails injected per repo type |
| **Heuristic Fallback** | If LLM is down, deterministic regex-based fallback ensures OOMKill fixes still work |
| **Single-worker queue** | Prevents race conditions; duplicate incident signatures are de-duplicated automatically |
| **Jira + Email handoff** | Automated SDE notification with full log context when AI fails or can't solve |

---

## 🗺️ Full Component Interaction

```mermaid
flowchart TD
    subgraph K8S["☸️ Kubernetes Cluster"]
        BE["cummins-backend\n(Node.js :5000)"]
        FE["cummins-frontend\n(Nginx :80)"]
    end

    subgraph MONGO["🗄️ MongoDB"]
        LOGS[("ai_logging\ncluster_logs")]
        TRACKER[("aiops_tracker\nissues")]
    end

    subgraph PIPELINE["🧠 AI Pipeline (:8000)"]
        POLLER["poller_job.py\n(background thread)"]
        API["api_server.py\nFastAPI + LangGraph"]
    end

    subgraph WORKER["🔧 Aider Worker (:9000)"]
        AIDER["aider_worker_service.py\nAider + git + GitHub API"]
    end

    subgraph OUTPUTS["📤 Outputs"]
        GH["GitHub\nPull Request"]
        JIRA["Jira Issue\n(on SDE handoff)"]
        EMAIL["SMTP Email\n(on SDE handoff)"]
        DASH["cummins-dashboard\n(Next.js :3000)"]
    end

    BE -->|writes metrics/logs| LOGS
    POLLER -->|polls every 10s| LOGS
    POLLER -->|POST /trigger-triage| API
    API -->|append step| TRACKER
    API -->|POST /execute| AIDER
    AIDER -->|git commit + push| GH
    AIDER -->|PR URL| API
    API -->|on SDE handoff| JIRA
    API -->|on SDE handoff| EMAIL
    TRACKER -->|GET /issues| DASH
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **AI Orchestration** | LangGraph ≥ 0.2, LangChain Core |
| **LLM** | Claude 3.5 Sonnet via FastRouter (OpenAI-compatible API) |
| **Code Editor Agent** | Aider (autonomous git-aware code editing) |
| **API Gateway** | FastAPI + Uvicorn |
| **Database** | MongoDB (`ai_logging` for logs, `aiops_tracker` for incidents) |
| **Notifications** | Jira Cloud REST API v3, SMTP email |
| **Frontend** | Next.js 14 (App Router), React 18 |
| **App Backend** | Node.js + Express 4, Mongoose |
| **Infrastructure** | Kubernetes, Docker |
| **CI / Version Control** | GitHub API (PR automation) |

---

## 🚀 Quick Start

### 1 — Clone the repo
```bash
git clone https://github.com/Parikshit09-coder/Cummins-ZeroScale.git
cd Cummins-ZeroScale
```

### 2 — Start the AI Pipeline
```bash
cd services/cummins-ai-pipeline
cp .env.example .env          # fill in API keys
pip install -r requirements.txt
python api_server.py          # starts on :8000
```

### 3 — Start the Aider Worker
```bash
# In a second terminal, from services/cummins-ai-pipeline:
uvicorn aider_worker_service:app --host 0.0.0.0 --port 9000
```

### 4 — Start the Dashboard
```bash
cd apps/cummins-dashboard
npm install
npm run dev                   # starts on :3000
```

### 5 — Deploy to Kubernetes
```bash
kubectl apply -f infra/Cummins-Software-hackathon-k8s/secret.yaml
kubectl apply -f infra/Cummins-Software-hackathon-k8s/deployment.yaml
kubectl apply -f infra/Cummins-Software-hackathon-k8s/service.yaml
```

---

## 🔑 Required Environment Variables

| Variable | Service | Description |
|---|---|---|
| `FASTROUTER_API_KEY` | ai-pipeline | FastRouter/Claude API key |
| `LOG_DB_URI` | ai-pipeline | MongoDB URI for cluster logs |
| `TRACKER_DB_URI` | ai-pipeline | MongoDB URI for issue tracker |
| `GH_TOKEN` | aider-worker | GitHub PAT (repo read+write) |
| `GH_OWNER` | aider-worker | GitHub org/username |
| `APP_REPO_PATH` | aider-worker | Absolute path to local app repo clone |
| `K8S_REPO_PATH` | aider-worker | Absolute path to local k8s repo clone |
| `JIRA_BASE_URL` | ai-pipeline | Jira Cloud URL (optional) |
| `JIRA_API_TOKEN` | ai-pipeline | Jira API token (optional) |
| `SDE_HANDOFF_EMAIL_TO` | ai-pipeline | On-call engineer email (optional) |
| `SMTP_HOST` | ai-pipeline | SMTP server for email handoff (optional) |

---

## 🎯 Supported Anomaly Types

| Anomaly | Target | AI Action |
|---|---|---|
| `OOMKilled` | k8s | Increase memory in `deployment.yaml` |
| `CrashLoopBackOff` | k8s | Investigate + apply resource/config fix |
| `scale_up_memory` | k8s | Scale memory tier up in `deployment.yaml` |
| `scale_up_replicas` | k8s | Increase replica count |
| `scale_down` | k8s | Reduce memory/replicas to save cost |
| `app_500_error` | app | Fix error handling in `backend/` |
| `app_400_error` | app | Fix input validation in `backend/` |
| `health_check_failure` | app | Repair `/health` route |
| `cpu_loop` | app | Remove/async-ify blocking CPU work |
| DoS Attack | any | **Circuit breaker halt** — no AI remediation |
| `unknown` | any | **SDE handoff** — Jira + email alert |

---

## 📋 API Reference (Quick)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/trigger-triage` | Submit incident for AI remediation |
| `GET` | `/incident/{id}` | Get current incident state |
| `GET` | `/incident/{id}/timeline` | Full step-by-step timeline from DB |
| `GET` | `/issues` | List last 50 incidents (dashboard feed) |
| `GET` | `/incidents` | In-memory incident list (lightweight) |
| `GET` | `/health` | Liveness probe |
| `POST` | `/edge-test/*` | Pre-built test scenarios |

---

## 🏆 Hackathon Highlights

- **Zero human intervention** for known anomaly types
- **DoS-aware**: circuit breaker prevents AI from being "fooled" by attacks
- **Guardrailed AI**: permitted memory tiers enforced, CPU edits forbidden
- **Hybrid AI + Heuristic**: 100% reliability even when LLM is unavailable
- **Full audit trail**: every AI decision logged to MongoDB with millisecond timestamps
- **Live dashboard**: real-time incident timeline visible on the ops dashboard

---

## 📄 Sub-module READMEs

| Module | README |
|---|---|
| AI Pipeline | [`services/cummins-ai-pipeline/README.md`](services/cummins-ai-pipeline/README.md) |
| App (Backend + Frontend) | [`apps/Cummins-Software-hackathon-app/README.md`](apps/Cummins-Software-hackathon-app/README.md) |
| Ops Dashboard | [`apps/cummins-dashboard/README.md`](apps/cummins-dashboard/README.md) |
| Kubernetes Infra | [`infra/Cummins-Software-hackathon-k8s/README.md`](infra/Cummins-Software-hackathon-k8s/README.md) |
