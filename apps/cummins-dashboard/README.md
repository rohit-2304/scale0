# 📊 Cummins Ops Dashboard

Real-time AIOps operations dashboard built with **Next.js 14** (App Router). Displays live incident timelines, AI decision steps, and system health — fed directly from the `aiops_tracker` MongoDB collection via the AI Pipeline's `/issues` endpoint.

---

## Features

- **Live incident feed** — polls `/issues` API for newest incidents
- **Step-by-step timeline** — visualises every LangGraph node execution with status badges and duration
- **Status at a glance** — colour-coded incident states: `resolved`, `in_progress`, `sde_handoff`, `dos_blocked`, `escalated`
- **PR links** — resolved incidents show the direct GitHub PR URL

---

## Architecture

```mermaid
flowchart LR
    subgraph DASH["Next.js Dashboard (:3000)"]
        APP["app/\n(App Router pages)"]
        COMP["components/\n(UI components)"]
        LIB["lib/\n(API client helpers)"]
    end

    subgraph API["AI Pipeline (:8000)"]
        ISS["GET /issues\n(last 50 incidents)"]
        TML["GET /incident/{id}/timeline\n(full step log)"]
    end

    MONGO[("MongoDB\naiops_tracker")]

    APP --> LIB --> ISS & TML
    ISS --> MONGO
    TML --> MONGO
```

---

## Running Locally

```bash
npm install
npm run dev       # → http://localhost:3000
```

**Required**: The AI Pipeline must be running at `http://localhost:8000` (or set `NEXT_PUBLIC_API_URL` in `.env.local`).

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | AI Pipeline base URL |

---

## Tech Stack

| | |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Linting | ESLint |
