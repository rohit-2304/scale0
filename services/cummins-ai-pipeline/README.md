# 🤖 Cummins AI Self-Healing Pipeline

> The autonomous brain of the ZeroScale AIOps platform.  
> Detects infrastructure & application anomalies and fixes them — from raw log to merged GitHub PR — without human intervention.

---

## 📋 Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [LangGraph Workflow](#langgraph-workflow)
- [Node Reference](#node-reference)
- [Anomaly Detection](#anomaly-detection)
- [DoS Circuit Breaker](#dos-circuit-breaker)
- [SDE Handoff](#sde-handoff)
- [Data Flow](#data-flow)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Running Locally](#running-locally)

---

## Overview

The pipeline is composed of **two FastAPI services** connected by a **LangGraph state machine**, plus a background **Log Poller**:

| Service | File | Port | Responsibility |
|---|---|---|---|
| **Triage Gateway** | `api_server.py` | `:8000` | Incident ingestion, de-duplication, queue management, LangGraph execution |
| **Aider Worker** | `aider_worker_service.py` | `:9000` | Sandboxed code editing — clones repo → runs Aider → opens GitHub PR |
| **Log Poller** | `poller_job.py` | — | Background thread — polls MongoDB, detects anomalies, dispatches to gateway |

```mermaid
flowchart LR
    MG[("MongoDB\ncluster_logs")]
    PJ["poller_job.py\n(background)"]
    AS["api_server.py\n:8000"]
    WF["workflow.py\nLangGraph"]
    AW["aider_worker\n:9000"]
    GH["GitHub\nPull Request"]

    MG -->|poll every 10s| PJ
    PJ -->|POST /trigger-triage| AS
    AS -->|run_incident| WF
    WF -->|POST /execute| AW
    AW -->|git commit + push| GH
    GH -->|PR URL| AW
    AW -->|aider_output| WF
```

---

## System Architecture

```mermaid
flowchart TB
    subgraph POLLER["📡 Log Poller (poller_job.py)"]
        direction LR
        P1["Poll MongoDB\nevery 10s"]
        P2["_detect_anomaly\nLayer 1: CPU/RPS/Mem metrics\nLayer 2: Signal string match"]
        P3["Debounce\n120s per pod+type"]
        P4["POST /trigger-triage"]
        P1 --> P2 --> P3 --> P4
    end

    subgraph GATEWAY["🧠 Triage Gateway (api_server.py :8000)"]
        direction LR
        G1["Validate\nTriageRequest"]
        G2["De-duplicate\nby signature"]
        G3["Enqueue\nincident"]
        G4["Queue Worker\n(single thread)"]
        G5["run_incident\nLangGraph"]
        G1 --> G2 --> G3 --> G4 --> G5
    end

    subgraph GRAPH["⚙️ LangGraph Workflow (workflow.py + nodes.py)"]
        direction TB
        N0["Assess_Threat_Level"]
        N1["Assess_Feasibility"]
        N2["Draft_Aider_Prompt\nClaude 3.5 Sonnet"]
        N3["Execute_Aider_Worker"]
        N4["Evaluate_Work"]
        N5["Finalize_PR"]
        N6["Handoff_To_SDE"]
        N0 --> N1 --> N2 --> N3 --> N4 --> N5
        N4 --> N6
        N1 --> N6
    end

    subgraph WORKER["🔧 Aider Worker (aider_worker_service.py :9000)"]
        direction LR
        W1["Parse\naider_prompt JSON"]
        W2["git checkout\nnew fix branch"]
        W3["aider --yes-always\n(AI code edit)"]
        W4["kubectl diff /\nnpm test (validate)"]
        W5["git commit\n+ push"]
        W6["GitHub API\nopen PR"]
        W1 --> W2 --> W3 --> W4 --> W5 --> W6
    end

    subgraph TRACKER["🗄️ MongoDB Tracker (tracker.py)"]
        T1[("aiops_tracker\nissues collection\n+ timeline array")]
    end

    POLLER --> GATEWAY
    GATEWAY --> GRAPH
    GRAPH --> WORKER
    GRAPH --> TRACKER
    WORKER --> TRACKER
```

---

## LangGraph Workflow

The pipeline is a **directed conditional state machine** built with LangGraph. Every node reads the full `IncidentState` dict, performs its work, and returns an updated state.

### Complete Graph

```mermaid
flowchart TD
    START([🚀 Incident Received]) --> ATL

    ATL["🔍 Assess_Threat_Level\nChecks is_dos_attack flag"]
    ATL --> DR{dos_router}

    DR -->|"is_dos_attack = true"| TDP
    DR -->|"is_dos_attack = false"| AF

    TDP["🚨 Trigger_DoS_Placeholder\nLog attacker IPs\nSet status = dos_blocked\nFuture: AWS WAF / K8s NetworkPolicy"]
    TDP --> E1([END — dos_blocked])

    AF["🧪 Assess_Feasibility\nDetect anomaly type\nCheck if AI-solvable"]
    AF --> FR{feasibility_router}

    FR -->|"anomaly known & solvable"| DAP
    FR -->|"anomaly = unknown\nor unsupported repo"| HTS_A

    DAP["🧠 Draft_Aider_Prompt\nClaude 3.5 Sonnet via FastRouter\nProduces strict JSON fix plan\nFalls back to heuristic if LLM fails"]
    DAP --> EAW

    EAW["⚙️ Execute_Aider_Worker\nPOST :9000/execute\nAider edits code in target repo\nOpens GitHub PR"]
    EAW --> EW

    EW["🔎 Evaluate_Work\nScan aider_output for:\n• PR URL (success)\n• explicit failure markers"]
    EW --> ER{evaluation_router}

    ER -->|"status = resolved"| FPR
    ER -->|"fix failed"| HTS_B

    FPR["✅ Finalize_PR\nExtract PR URL\nUpdate tracker → resolved\nLog conclusion"]
    FPR --> E2([END — resolved ✅])

    HTS_A["📮 Handoff_To_SDE\nCreate Jira Issue\nSend SMTP Email\nFull log context attached"]
    HTS_B["📮 Handoff_To_SDE\nCreate Jira Issue\nSend SMTP Email\nFull log context attached"]

    HTS_A --> E3([END — sde_handoff])
    HTS_B --> E4([END — sde_handoff])

    style START fill:#0ea5e9,color:#fff,stroke:none
    style E1 fill:#ef4444,color:#fff,stroke:none
    style E2 fill:#22c55e,color:#fff,stroke:none
    style E3 fill:#f59e0b,color:#fff,stroke:none
    style E4 fill:#f59e0b,color:#fff,stroke:none
    style TDP fill:#fca5a5,stroke:#ef4444
    style DAP fill:#c7d2fe,stroke:#6366f1
    style EAW fill:#c7d2fe,stroke:#6366f1
    style HTS_A fill:#fde68a,stroke:#f59e0b
    style HTS_B fill:#fde68a,stroke:#f59e0b
```

### Routing Table

| Router | Condition | Next Node |
|---|---|---|
| `dos_router` | `is_dos_attack == True` | `Trigger_DoS_Placeholder` |
| `dos_router` | `is_dos_attack == False` | `Assess_Feasibility` |
| `feasibility_router` | `status == "sde_handoff"` | `Handoff_To_SDE` |
| `feasibility_router` | anything else | `Draft_Aider_Prompt` |
| `evaluation_router` | `status == "resolved"` | `Finalize_PR` |
| `evaluation_router` | anything else | `Handoff_To_SDE` |

---

## Node Reference

### `Assess_Threat_Level` — DoS Circuit Breaker
- **Reads**: `is_dos_attack`, `attacker_ips`
- **Action**: Logs the DoS flag, appends to tracker timeline — no state mutation
- **Future**: Will auto-detect DoS signals from `raw_log`

### `Trigger_DoS_Placeholder` — Circuit Breaker Halt
- **Reads**: `attacker_ips`
- **Action**: Logs IPs, sets `status="dos_blocked"`, halts graph
- **Future**: Will call AWS WAF / K8s NetworkPolicy to block the IPs

### `Assess_Feasibility` — AI Suitability Gate
- **Reads**: `raw_log`, `target_repo`
- **Action**: Runs `_detect_anomaly()` — returns `sde_handoff` if type is `unknown` or repo unsupported

### `Draft_Aider_Prompt` — AI Manager
- **Reads**: `raw_log`, `target_repo`, `attempt_count`, `test_results`
- **Action**:
  1. Calls **Claude 3.5 Sonnet** via FastRouter (temp=0.1, max_tokens=1024)
  2. Validates response is parseable JSON
  3. Falls back to **deterministic heuristic** if LLM fails
- **Guardrails injected per repo**:
  - `k8s` → only `deployment.yaml`; memory tiers `[128, 256, 512, 1024]` Mi; CPU edits forbidden
  - `app` → only `backend/` directory; no `package.json` or YAML changes
- **Output**: `aider_prompt` (JSON with `task`, `file`/`directory`, `instruction`, `guardrails`)

### `Execute_Aider_Worker`
- **Reads**: `aider_prompt`, `incident_id`, `target_repo`
- **Action**: POSTs to Aider Worker at `:9000/execute`
- **Output**: `aider_output` (Aider stdout + PR URL)

### `Evaluate_Work` — Success Detector
- **Reads**: `aider_output`, `test_results`
- **Action**: Scans output for GitHub PR URLs and explicit failure markers
- **Output**: `status="resolved"` or `status="sde_handoff"`

### `Finalize_PR`
- **Reads**: `aider_output`
- **Action**: Extracts PR URL, marks tracker `resolved`, logs conclusion

### `Handoff_To_SDE` — Human Escalation
- **Action**:
  1. Creates **Jira issue** (Cloud API v3 ADF format, falls back to v2)
  2. Sends **SMTP email** with full incident JSON + log excerpt + AI notes

---

## Anomaly Detection

Two-layer strategy in `poller_job.py` and `nodes.py`:

### Layer 1 — Adaptive Resource Scoring (quantitative)

```mermaid
flowchart TD
    IN["Pod State from MongoDB\n(CPU%, RPS, Mem%)"]
    CL{"CPU limit\navailable?"}
    ML{"Mem limit\navailable?"}
    MS["Compute scale_up_score\nCPU ≥ 65% → +1\nCPU ≥ 90% → +1\nRPS ≥ 1200 → +1\nRPS ≥ 5000 → +1\nMem ≥ 75% → +1\nMem ≥ 90% → +1"]
    MC{"Mem% ≥ 90%\nOR score ≥ 3?"}
    SUM{"scale_up_score ≥ 3\nAND mem < max?"}
    SD{"CPU < 20%\nAND RPS < 300\nAND mem < 75%?"}
    SUP_M[/"scale_up_memory"/]
    SUP_R[/"scale_up_replicas"/]
    SDN[/"scale_down"/]
    UNK[/"unknown → SDE handoff"/]

    IN --> CL
    CL -->|"missing"| UNK
    CL -->|"ok"| ML
    ML -->|"missing"| UNK
    ML -->|"ok"| MS
    MS --> MC
    MC -->|"yes: memory pressure"| SUP_M
    MC -->|"no"| SUM
    SUM -->|"yes: scale memory first"| SUP_M
    SUM -->|"no: already at max"| SUP_R
    MS --> SD
    SD -->|"yes: low pressure"| SDN
```

### Layer 2 — Signal String Matching (qualitative)

| Signal String | Anomaly Type | Target Repo |
|---|---|---|
| `CHAOS: Simulated 500` | `app_500_error` | `app` |
| `CHAOS: Simulated 400` | `app_400_error` | `app` |
| `CHAOS: Health check` | `health_check_failure` | `app` |
| `CHAOS: CPU Loop` | `cpu_loop` | `app` |
| `OOMKilled` | `oom_killed` | `k8s` |
| `CrashLoopBackOff` | `crash_loop` | `k8s` |
| `Peak traffic spike detected` | `scale_up_replicas` | `k8s` |
| `Traffic reduced significantly` | `scale_down` | `k8s` |

> **Debounce**: each `{pod_name}::{anomaly_type}` key is suppressed for **120 seconds** after triggering to prevent alert storms.

---

## DoS Circuit Breaker

```mermaid
flowchart LR
    INC["Incident arrives\nvia /trigger-triage"]
    CHK{is_dos_attack?}
    HALT["🚨 Halt pipeline\nLog attacker IPs\nstatus = dos_blocked\nNo AI work performed"]
    NORM["✅ Normal remediation\nAssess → Draft → Execute → PR"]
    WAF["[Future]\nAWS WAF block\nK8s NetworkPolicy"]

    INC --> CHK
    CHK -->|"true"| HALT
    CHK -->|"false"| NORM
    HALT --> WAF
```

The flag is set externally by:
1. An upstream threat detector (future)
2. API caller passing `"is_dos_attack": true`
3. The `/edge-test/dos-block` edge-test endpoint

---

## SDE Handoff

```mermaid
flowchart TD
    HTS["Handoff_To_SDE triggered"]

    subgraph JIRA["Jira Integration"]
        J1["POST /rest/api/3/issue\nADF format + labels\naiops, sde-handoff"]
        J2{"Success?"}
        J3["Fallback: POST /rest/api/2/issue\nPlain text format"]
        J4["Return jira_key"]
        J1 --> J2
        J2 -->|"yes"| J4
        J2 -->|"no"| J3
        J3 --> J4
    end

    subgraph EMAIL["SMTP Email"]
        E1["Build email body\nincident JSON +\nraw_log (12k chars) +\nAI notes + Aider output"]
        E2["smtp.starttls\nsmtp.login\nsmtp.send_message"]
    end

    HTS --> J1
    HTS --> E1
    E1 --> E2
    J4 --> DONE["Update tracker\nstatus = sde_handoff"]
    E2 --> DONE
```

---

## Data Flow

### Incident Lifecycle

```mermaid
sequenceDiagram
    participant MongoDB as 🗄️ MongoDB
    participant Poller as 📡 Poller
    participant API as 🧠 API Gateway
    participant Graph as ⚙️ LangGraph
    participant LLM as 🤖 Claude 3.5
    participant Worker as 🔧 Aider Worker
    participant GitHub as 🐙 GitHub
    participant Tracker as 📋 Tracker DB

    MongoDB->>Poller: New log entry (anomaly signals)
    Poller->>Poller: _detect_anomaly() → score or string match
    Poller->>Poller: Check debounce cache (120s TTL)
    Poller->>API: POST /trigger-triage {incident_id, raw_log, anomaly_type}

    API->>API: De-duplicate by signature
    API->>Tracker: create_issue()
    API->>API: Enqueue incident

    API->>Graph: run_incident(IncidentState)
    Graph->>Tracker: append_step("Assess_Threat_Level")
    Graph->>Tracker: append_step("Assess_Feasibility")
    Graph->>LLM: Chat completion (system prompt + guardrails + raw_log)
    LLM-->>Graph: JSON fix plan {task, file, instruction}
    Graph->>Tracker: append_step("Draft_Aider_Prompt")

    Graph->>Worker: POST /execute {incident_id, target_repo, aider_prompt}
    Worker->>Worker: git checkout -b aiops/fix-INC-XXX
    Worker->>Worker: aider --yes-always --message instruction
    Worker->>Worker: kubectl diff / npm test (validate)
    Worker->>Worker: git commit + push
    Worker->>GitHub: POST /repos/.../pulls (open PR)
    GitHub-->>Worker: PR URL
    Worker-->>Graph: {status, output, pr_url}

    Graph->>Graph: Evaluate_Work → check for PR URL
    Graph->>Tracker: update_status("resolved", pr_url=...)
    Graph->>Tracker: append_step("Finalize_PR")
    Graph-->>API: final IncidentState
    API->>API: Store in _incident_store
```

### IncidentState Schema

```mermaid
classDiagram
    class IncidentState {
        +str incident_id
        +Literal target_repo
        +str raw_log
        +bool is_dos_attack
        +List~str~ attacker_ips
        +str manager_instructions
        +str aider_prompt
        +str aider_output
        +str test_results
        +int attempt_count
        +Literal status
        +Optional~str~ error_message
    }

    class Status {
        <<enumeration>>
        pending
        in_progress
        resolved
        dos_blocked
        sde_handoff
        escalated
    }

    class TargetRepo {
        <<enumeration>>
        app
        k8s
    }

    IncidentState --> Status
    IncidentState --> TargetRepo
```

---

## API Reference

### Triage Gateway (`:8000`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/trigger-triage` | Submit incident for AI remediation |
| `GET` | `/incident/{id}` | Get current incident state (in-memory) |
| `GET` | `/incident/{id}/timeline` | Full step-by-step timeline (MongoDB) |
| `GET` | `/incidents` | List all incidents in memory |
| `GET` | `/issues` | List last 50 issues from MongoDB (dashboard feed) |
| `GET` | `/health` | Liveness probe |
| `POST` | `/edge-test/code-edit-app` | Simulate health-check failure (app) |
| `POST` | `/edge-test/code-edit-k8s` | Simulate OOMKill (k8s) |
| `POST` | `/edge-test/k8s-reduce-memory` | Simulate scale-down signal |
| `POST` | `/edge-test/dos-block` | Simulate DoS attack |
| `POST` | `/edge-test/sde-redirect` | Simulate unknown anomaly → SDE handoff |
| `POST` | `/edge-test/duplicate-alert` | Simulate duplicate alert de-duplication |

**Example: Submit an incident**
```bash
curl -X POST http://localhost:8000/trigger-triage \
  -H "Content-Type: application/json" \
  -d '{
    "target_repo": "k8s",
    "raw_log": "OOMKilled detected for backend deployment.",
    "is_dos_attack": false
  }'
```

### Aider Worker (`:9000`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/execute` | Run Aider fix + open GitHub PR |
| `GET` | `/health` | Liveness probe |

---

## Configuration

### Core Variables

| Variable | Default | Description |
|---|---|---|
| `FASTROUTER_API_KEY` | — | FastRouter/Claude API key |
| `FASTROUTER_BASE_URL` | `https://go.fastrouter.ai/api/v1` | LLM API base URL |
| `FASTROUTER_MODEL` | `anthropic/claude-sonnet-4-20250514` | Model to use |
| `LOG_DB_URI` | — | MongoDB URI for cluster logs |
| `LOG_DB_NAME` | `ai_logging` | Log database name |
| `LOG_COLLECTION` | `cluster_logs` | Log collection name |
| `TRACKER_DB_URI` | falls back to `LOG_DB_URI` | MongoDB URI for issue tracker |
| `TRACKER_DB_NAME` | `aiops_tracker` | Tracker database name |
| `POLL_INTERVAL_SECONDS` | `10` | Poller sleep interval |
| `DEBOUNCE_TTL_SECONDS` | `120` | Suppress repeat alerts per pod+type |
| `TRIAGE_API_URL` | `http://localhost:8000` | Poller → Gateway URL |
| `WORKER_BASE_URL` | ngrok URL | Gateway → Worker URL |

### Aider Worker Variables

| Variable | Default | Description |
|---|---|---|
| `GH_TOKEN` | — | GitHub PAT (repo read+write) |
| `GH_OWNER` | — | GitHub org/username |
| `APP_REPO_NAME` | `Cummins-Software-hackathon-app` | App repo name |
| `K8S_REPO_NAME` | `Cummins-Software-hackathon-k8s` | K8s repo name |
| `APP_REPO_PATH` | — | Absolute path to local app repo clone |
| `K8S_REPO_PATH` | — | Absolute path to local k8s repo clone |
| `AIDER_MODEL` | `gemini/gemini-1.5-pro` | Model Aider uses for code edits |

### Notification Variables (optional)

| Variable | Description |
|---|---|
| `JIRA_BASE_URL` | Jira Cloud base URL |
| `JIRA_PROJECT_KEY` | Project key (e.g. `OPS`) |
| `JIRA_EMAIL` | Jira account email |
| `JIRA_API_TOKEN` | Jira API token |
| `SDE_HANDOFF_EMAIL_TO` | Comma-separated recipient list |
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | Default: `587` |
| `SMTP_USE_TLS` | Default: `true` |

---

## Running Locally

```bash
# 1 — Install dependencies
pip install -r requirements.txt

# 2 — Configure environment
cp .env.example .env   # Edit with your keys and MongoDB URIs

# 3 — Start Triage Gateway (includes embedded poller thread)
python api_server.py
# → http://localhost:8000
# → Interactive docs: http://localhost:8000/docs

# 4 — Start Aider Worker (separate terminal)
uvicorn aider_worker_service:app --host 0.0.0.0 --port 9000

# 5 — Test with a built-in edge scenario
curl -X POST http://localhost:8000/edge-test/code-edit-k8s
# Then poll for result:
curl http://localhost:8000/incident/<returned-incident-id>
```

---

## File Reference

| File | Lines | Purpose |
|---|---|---|
| `api_server.py` | 511 | FastAPI gateway: endpoints, queue, dedup, graph invocation |
| `poller_job.py` | 531 | MongoDB poller: adaptive anomaly detection, dispatch to triage |
| `nodes.py` | 1123 | All 8 LangGraph node functions |
| `workflow.py` | 189 | Graph assembly (`StateGraph`) and `run_incident()` helper |
| `graph_state.py` | 50 | `IncidentState` TypedDict definition |
| `tracker.py` | 270 | MongoDB issue tracker (timeline, status updates) |
| `aider_worker_service.py` | 307 | Sandboxed Aider executor + GitHub PR opener |
| `requirements.txt` | 20 | Python dependencies |
