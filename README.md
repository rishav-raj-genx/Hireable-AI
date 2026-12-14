# Hireable — Autonomous AI Placement Readiness & Career Intelligence Platform

[![Live Deployment](https://img.shields.io/badge/Live%20App-placement--readiness--copilot.vercel.app-D93829?style=for-the-badge)](https://placement-readiness-copilot.vercel.app)
[![SVC Buildathon 2026](https://img.shields.io/badge/SVC%20Buildathon%202026-Problem%20Statement%2001-1D4EA2?style=for-the-badge)](https://www.svctechai.com/buildathon.html)
[![Architecture](https://img.shields.io/badge/Microservices-4%20Isolated%20Services-0f8f74?style=for-the-badge)](#system-architecture--service-topology)

> **Live Production Deployment**: **[https://placement-readiness-copilot.vercel.app](https://placement-readiness-copilot.vercel.app)**  
> **Track**: **Problem Statement 01 (PS01) — AI-Powered Education & Career Intelligence Platform**  
> **Aligned Focus Areas**: *AI Resume Analyzer · Career Recommendation Engine · Personalized Learning Path Generator · AI Interview Preparation Assistant · Student Performance Prediction · Smart Student Management*

---

## Table of Contents
1. [Overview & Problem Statement Alignment](#overview--problem-statement-alignment)
2. [Product Walkthrough & Live Screenshots](#product-walkthrough--live-screenshots)
3. [System Architecture & Service Topology](#system-architecture--service-topology)
4. [AI / ML & Evaluation Pipeline](#ai--ml--evaluation-pipeline)
5. [Deterministic 7-Component Readiness Score](#deterministic-7-component-readiness-score)
6. [Tech Stack](#tech-stack)
7. [Repository Structure](#repository-structure)
8. [How to Run Locally](#how-to-run-locally)
9. [Environment Configuration](#environment-configuration)
10. [API Endpoints & Database Schema](#api-endpoints--database-schema)
11. [Security, Privacy & Compliance](#security-privacy--compliance)
12. [Detailed Technical Documentation](#detailed-technical-documentation)

---

## Overview & Problem Statement Alignment

Students preparing for technical placements often discover critical gaps—poor ATS formatting, unverified project deployments, leaked credentials in public repositories, or weak system-design articulation—only **after** receiving company rejections. Existing tools are fragmented: generic resume checkers do not cross-reference GitHub code quality, and mock interview bots are ungrounded in the candidate's actual claimed projects.

**Hireable** solves this with a closed-loop, evidence-backed **Career Intelligence & Placement Readiness Platform** built across four isolated microservices:

| PS01 Focus Area | Hireable Capability | Implementation Module |
| :--- | :--- | :--- |
| **AI Resume Analyzer** | Multi-format PDF/DOCX parsing, 1-page rule, ATS section & action-verb audit, quantified-impact detection | `profile-review-api/` (`PyMuPDF`, `python-docx`, LangChain) |
| **AI Interview Preparation Assistant** | 2-round assessment: 15–20 min adaptive project-grounded oral/text viva + live Monaco IDE coding challenge | `mock-interview/` + `frontend-core/` (LiveKit, Deepgram, AST Sandbox) |
| **Student Performance Prediction** | Deterministic 7-component Placement Readiness Score ($S \in [0, 100]$) with 3 readiness tiers & $\pm 0.0$ variance | `automation-and-job-discovery/src/readiness_score/calculator.py` |
| **Personalized Learning Path Generator** | Ranked **Next Best Actions** & curvy milestone roadmap computed by maximum potential score lift | `frontend-core/lib/readiness-calculator.ts`, `CurvyRoadmapTimeline.tsx` |
| **Career Recommendation Engine** | Boolean query parser + compliant job aggregation (Greenhouse, Lever, RSS, JSearch) ranked by skill overlap + 6-stage Kanban tracker | `automation-and-job-discovery/src/job_discovery/`, `frontend-core/lib/jsearch-service.ts` |
| **Smart Student Management** | Faculty/placement-staff admin portal for cohort analytics, campus-exclusive job postings, viva audio replay, and mark overrides | `frontend-core/app/(admin)/`, `app/api/admin/` |

---

## Product Walkthrough & Live Screenshots

Try the deployed application directly at **[https://placement-readiness-copilot.vercel.app](https://placement-readiness-copilot.vercel.app)** (includes an interactive 5-step tour and guest preview mode).

| Candidate Sign-In & Onboarding | 5-Step Guided Onboarding Tour |
| :---: | :---: |
| ![Candidate Sign Up](docs/screenshots/02-candidate-signup.png) | ![Profile Intake Tour](docs/screenshots/03-tour-profile-intake.jpg) |
| *Two-step candidate onboarding with role & evidence setup* | *Guided evidence intake across Resume, LinkedIn, GitHub, LeetCode* |

| Readiness Dashboard & Breakdown | Document Ingestion & Proof of Work |
| :---: | :---: |
| ![Readiness Breakdown](docs/screenshots/07-readiness-breakdown.jpg) | ![Document Ingestion](docs/screenshots/06-document-ingestion.jpg) |
| *Multi-pillar Readiness Breakdown & ranked Next Best Actions* | *PDF/DOCX Resume & LinkedIn PDF upload with live re-indexing* |

| Two-Round Interview Practice | Target Role Calibration |
| :---: | :---: |
| ![Two-Round Interview](docs/screenshots/08-two-round-interview.jpg) | ![Target Role Calibration](docs/screenshots/04-tour-target-role.jpg) |
| *Round 1 Technical Viva + Round 2 Monaco IDE Coding Exercise* | *Role-calibrated rubric & difficulty customization* |

---

## System Architecture & Service Topology

Hireable uses a **four-service microservices architecture** so compute-heavy headless browser rendering, real-time WebRTC audio streams, and document parsing remain isolated from the Next.js user interface.

```mermaid
graph TD
    subgraph Client["Frontend Core — Next.js 14 App Router (:3000)"]
        Browser["Student / Faculty Browser"]
        UI["React 18 + Tailwind + Zustand (In-Memory Auth)"]
        Monaco["Monaco Code Editor (DSA / Web Round 2)"]
        LKClient["LiveKit Client WebRTC SDK"]
    end

    subgraph Mesh["Python FastAPI Microservices Mesh"]
        ProfileAPI["Profile Review API (:8001)<br/>PyMuPDF • python-docx • PyGithub • LeetCode GraphQL • LangChain"]
        MockEngine["Mock Interview Engine (:8002)<br/>WebSocket • LiveKit Agents • AST Sandbox • ResilientLLM"]
        Automation["Automation & Job Discovery (:8003)<br/>Playwright 375x812 • Boolean Parser • Readiness Calculator"]
    end

    subgraph Data["Persistence & Object Storage"]
        Supabase[("Supabase PostgreSQL (RLS) / Local SQLite Fallback")]
        Bucket[("Supabase Storage: interview-recordings (Private Signed URLs)")]
    end

    subgraph Providers["Cloud AI & Zero-Cost Local Fallbacks"]
        Groq["Groq Cloud: llama-3.1-8b-instant / llama-3.3-70b"]
        Ollama["Local Ollama: llama3.1:8b ($0.00 Offline Mode)"]
        Deepgram["Deepgram Nova-3 (STT) & Aura-2 (TTS)"]
        LiveKit["LiveKit Cloud SFU"]
        JobSources["Compliant Sources: Greenhouse • Lever • RSS • JSearch"]
    end

    Browser --> UI
    UI --> Monaco
    UI --> LKClient
    UI -->|REST Proxy + Internal Bearer| ProfileAPI
    UI -->|WebSocket /ws/interview| MockEngine
    UI -->|REST Proxy + Internal Bearer| Automation
    LKClient <-->|WebRTC Audio| LiveKit
    LiveKit <-->|Agent Audio Pipeline| MockEngine
    MockEngine -->|STT / TTS| Deepgram
    MockEngine -->|Dialogue & Scoring| Groq
    MockEngine -.->|Offline Fallback| Ollama
    ProfileAPI -->|Structured Output Audits| Groq
    ProfileAPI -.->|Offline Fallback| Ollama
    Automation -->|Headless Mobile Probe| Browser
    Automation -->|Compliant Fetch| JobSources
    UI -->|RLS Queries| Supabase
    Automation -->|Persist Scores & Jobs| Supabase
    MockEngine -->|Persist Transcripts & Scores| Supabase
    MockEngine -->|Upload WAV| Bucket
```

### Microservices Summary

| Service | Directory | Port | Core Responsibilities |
| :--- | :--- | :---: | :--- |
| **Frontend Core** | `frontend-core/` | `3000` | Next.js 14.2 App Router UI, onboarding wizard, readiness ring & roadmap, Monaco IDE, `@dnd-kit/core` 6-stage Kanban tracker, LiveKit client, faculty `/admin` portal, and resilient API proxies with retry/backoff. |
| **Profile Review API** | `profile-review-api/` | `8001` | PDF (`fitz`/PyMuPDF) & DOCX (`python-docx`) extraction, ATS & action-verb audit, LinkedIn PDF review with copy-paste rewrites, PyGithub repo/GraphQL pinned-item/commit-hygiene/secret audit, and LeetCode GraphQL stats. |
| **Mock Interview Engine** | `mock-interview/` | `8002` | Full-duplex WebSocket & LiveKit voice interview loop grounded in parsed resume projects, `ResilientLLM` provider failover, Round 2 Python AST static validator + sandboxed coding evaluator, and canonical `v0` JSON result contract. |
| **Automation & Discovery** | `automation-and-job-discovery/` | `8003` | Playwright headless mobile viewport (`375x812`) live-link probe with SSRF protection, Boolean query AST parser, compliant Greenhouse/Lever/RSS job aggregator, and canonical 7-component Readiness Score engine. |

---

## AI / ML & Evaluation Pipeline

1. **Structured LLM Auditing (`profile-review-api/ai_reviewer.py`)**:
   - Uses LangChain `.with_structured_output()` backed by Pydantic schemas (`ReviewResult`, `GithubReview`, `LinkedInReviewResult`) to guarantee deterministic JSON outputs.
   - Multi-provider cascade (`LLM_PROVIDER=auto`): **Groq** (`llama-3.1-8b-instant`) → **OpenAI** (`gpt-4o-mini`, optional) → **Local Ollama** (`llama3.1:8b`) → deterministic **Static Heuristic Engine** fallback so the pipeline never crashes on upstream rate limits.
2. **GitHub Code Hygiene & Secret Scanner (`profile-review-api/github_service.py`)**:
   - Audits up to `GITHUB_REPO_LIMIT` repositories (clamped 1–15, default 6), queries GraphQL `pinnedItems`, checks 90-day commit activity, scores repository engineering maturity (0–100 across directory layout, dependency manifests, tests, linters, CI/CD `.github` workflows, and license), and runs regex secret scanning across files/diffs (AWS keys, GitHub PATs, OpenAI keys, RSA keys). Includes a 15-minute TTL cache and HTML fallback.
3. **Adaptive Two-Round Mock Interview (`mock-interview/`)**:
   - **Round 1 (Technical Viva)**: `agent/context_adapter.py` injects parsed resume projects and target role into an adaptive 15–20 minute interview state machine (`GroqLLM` / `OllamaLLM` via `ResilientLLM`), supporting both real-time WebRTC audio (LiveKit + Deepgram `nova-3` STT / `aura-2-thalia-en` TTS) and WebSocket text mode.
   - **Round 2 (Coding IDE)**: Candidate solves DSA/Web problems (`two_sum`, `lru_cache`, etc.) in Monaco Editor; `scoring/coding_evaluator.py` performs static Python AST inspection to block unsafe calls (`exec`, `eval`, `os`, `subprocess`, `socket`) before running test cases.
4. **Headless Mobile Live-Link Verifier (`automation-and-job-discovery/src/link_checker/checker.py`)**:
   - Launches Playwright Chromium (`375x812` mobile viewport, touch enabled, semaphore-bounded to 5 concurrent browsers) to verify HTTP status, HTTPS, viewport responsiveness, horizontal overflow, and runtime JS console errors—with strict SSRF blocking against RFC-1918 and cloud metadata IPs (`169.254.169.254`).

---

## Deterministic 7-Component Readiness Score

Implemented identically in Python (`automation-and-job-discovery/src/readiness_score/calculator.py`) and TypeScript (`frontend-core/lib/readiness-calculator.ts`) for **$\pm 0.0$ variance** across repeated runs:

$$S_{\text{total}} = \text{clamp}_{[0,100]}\!\left(0.25\,S_{\text{resume}} + 0.25\,S_{\text{projects}} + 0.20\,S_{\text{interview}} + 0.10\,S_{\text{github}} + 0.10\,S_{\text{coding}} + 0.05\,S_{\text{linkedin}} + 0.05\,S_{\text{co-curricular}}\right)$$

where each project's score is:

$$S_{\text{project}} = 0.40\,S_{\text{live\_link}} + 0.40\,S_{\text{code\_quality}} + 0.20\,S_{\text{documentation}}$$

- **Readiness Tiers**: `Not ready` ($< 50$), `Almost ready` ($50 \le S < 75$), `Placement ready` ($\ge 75$).
- **Personalized Learning Path**: Any component below threshold automatically generates ranked `ActionItem` tasks ordered by maximum potential point gain.

---

## Tech Stack

- **Frontend**: Next.js 14.2 (App Router), React 18, TypeScript, Tailwind CSS, Radix UI, Framer Motion, GSAP, Lenis, Zustand 5.0, Recharts, Monaco Editor (`@monaco-editor/react`), `@dnd-kit/core`, `livekit-client`
- **Backend**: Python 3.12+, FastAPI, Uvicorn, Pydantic v2, `uv`, PyMuPDF (`fitz`), `python-docx`, `pypdf`, PyGithub, Playwright, Feedparser, Tenacity
- **AI / Voice**: LangChain, Groq (`llama-3.1-8b-instant` / `llama-3.3-70b-versatile`), Ollama (`llama3.1:8b`), OpenAI (`gpt-4o-mini` optional), Deepgram (`nova-3` STT & `aura-2` TTS), LiveKit Agents
- **Database & Auth**: Supabase PostgreSQL (with Row-Level Security across 25+ SQL migrations), Supabase Auth, Supabase Storage (`interview-recordings`), Local SQLite fallback

---

## Repository Structure

```text
Hireable-AI/
├── frontend-core/                 # Next.js 14 App Router UI, API proxies, Monaco IDE, Kanban tracker, Admin portal
├── profile-review-api/            # FastAPI (:8001) — Resume PDF/DOCX, LinkedIn, GitHub & LeetCode GraphQL audits
├── mock-interview/                # FastAPI (:8002) — WebSocket & LiveKit Viva + AST Coding Evaluator
├── automation-and-job-discovery/  # FastAPI (:8003) — Playwright Link Checker, Job Aggregator & Readiness Scorer
├── supabase/                      # Migrations & complete PostgreSQL RLS schema setup
├── scripts/                       # E2E simulation script
├── docs/                          # Architecture, Load Test, Privacy, Test Report & Cost Sheet + screenshots
├── package.json                   # Root workspace scripts
├── requirements.txt               # Consolidated Python dependencies
├── .env.example                   # Root environment template (no real secrets)
├── start-all.sh                   # Starts all 4 services locally with port checks
└── run-e2e.sh                     # Automated install + full 4-service E2E pipeline check
```

---

## How to Run Locally

### Prerequisites
- **Node.js** `>= 20.0.0` and **pnpm** `>= 9.0.0`
- **Python** `>= 3.12.0` and **uv** (`curl -LsSf https://astral.sh/uv/install.sh | sh`)

### Option 1: One-Command Install & End-to-End Verification
```bash
git clone https://github.com/rishav-raj-genx/Hireable-AI.git
cd Hireable-AI
cp .env.example frontend-core/.env.local
./run-e2e.sh --install
```
This installs `frontend-core` dependencies (`pnpm --frozen-lockfile`), syncs all three Python services via `uv sync`, installs Playwright Chromium, boots ports `3000`, `8001`, `8002`, and `8003`, executes a full E2E placement simulation (`scripts/e2e_simulation.py`), and exits cleanly.

### Option 2: Run All 4 Services for Interactive Development
```bash
./start-all.sh
```
Service endpoints once running:
- **Frontend UI**: `http://127.0.0.1:3000`
- **Profile Review API**: `http://127.0.0.1:8001/docs`
- **Mock Interview Engine**: `http://127.0.0.1:8002/docs`
- **Automation & Job Discovery**: `http://127.0.0.1:8003/docs`

### Option 3: 100% Free Local Offline Mode (Ollama + SQLite)
```bash
ollama run llama3.1:8b
USE_LOCAL_MODE=true PROFILE_LLM_PROVIDER=ollama INTERVIEW_PROVIDER_MODE=ollama_local ./start-all.sh
```

---

## Environment Configuration

See [`.env.example`](.env.example) in the repository root and per-service templates:
- [`frontend-core/.env.example`](frontend-core/.env.example)
- [`mock-interview/.env.example`](mock-interview/.env.example)
- [`automation-and-job-discovery/.env.example`](automation-and-job-discovery/.env.example)

> **Security Note**: No API keys, tokens, or credentials are committed in this repository. Copy `.env.example` locally and populate your own keys before running cloud mode.

---

## API Endpoints & Database Schema

- **Profile Review (`:8001`)**: `POST /extract-pdf`, `POST /review/resume`, `POST /review/linkedin`, `POST /review/github`, `POST /review/leetcode`
- **Mock Interview (`:8002`)**: `GET /health`, `WS /ws/interview`, `GET /api/interview/coding-problems`, `POST /api/interview/coding-evaluate`
- **Automation & Jobs (`:8003`)**: `POST /api/link-check`, `POST /api/discover-jobs`, `POST /api/calculate-readiness`
- **Frontend API (`:3000/api/*`)**: `/api/profile-review/analyze`, `/api/interview/start`, `/api/interview/coding`, `/api/interview/complete`, `/api/jobs/discover`, `/api/projects/check`, `/api/livekit/token`, `/api/admin/interviews/override`
- **Supabase Tables**: `profiles`, `interview_sessions`, `readiness_evaluations`, `discovered_jobs`, `applications`, `msot_jobs` (campus placement board), all governed by Row-Level Security (`auth.uid() = student_id` and `public.is_msot_admin()`).

---

## Security, Privacy & Compliance

- **Zero Unauthorized Scraping**: Explicitly enforces `FORBIDDEN_JOB_HOSTS = {"linkedin.com", "www.linkedin.com"}` in `aggregator.py`; job discovery uses only public Greenhouse/Lever APIs, permitted RSS feeds, and JSearch API.
- **SSRF Protection**: `link_checker/checker.py` blocks RFC-1918 private networks and cloud metadata endpoints (`169.254.169.254`).
- **AST Sandbox**: Candidate coding submissions are statically inspected via Python AST prior to execution.
- **Volatile Client Auth & Hard Delete**: LiveKit/interview session tokens stay in memory (not `localStorage`), and `DELETE /api/profile/delete` executes cascading removal across DB rows and `interview-recordings` storage.

---

## Detailed Technical Documentation

- [Architecture & System Design](docs/ARCHITECTURE.md)
- [Test Report & QA Verification](docs/TEST_REPORT.md)
- [Concurrency, Load & Capacity Plan](docs/LOAD_TEST_REPORT.md)
- [Cost Sheet & Unit Economics](docs/COST_SHEET.md)
- [Data Privacy, Retention & Security Policy](docs/PRIVACY_POLICY.md)
- [Production Capacity & AST Sandbox Report](docs/PRODUCTION_CAPACITY_AND_PRIVACY_REPORT.md)
- [Supporting Documents & Audit Dossier](docs/SUPPORTING_DOCUMENTS_AND_TEST_REPORT.md)
