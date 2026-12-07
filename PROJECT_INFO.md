# AI Sentinel — Complete Project Documentation & Future Updates

**Last Updated:** 2026-12-07  
**Version:** 1.0.0  
**Project Directory:** `C:\Users\Hp\.gemini\antigravity\scratch\ai-sentinel`

---

## 1. Project Overview

**AI Sentinel** is a lightweight, modular security firewall for Large Language Model (LLM) applications. It sits between end users and the LLM provider to inspect prompts, mask sensitive information, block prompt injection and jailbreak attempts, score request risk (`0–100`), scan model outputs before delivery, and record audit telemetry in SQLite.

### Design Constraints & Footprint
- **Technology Stack:** Python, FastAPI, HTML/CSS/JavaScript (zero Node/React build bloat), OpenAI Python SDK, SQLite (`sqlite3`), PyJWT, SlowAPI, Pydantic, Pytest.
- **Compact Size:** ~`0.16 MB` source code (`< 1 MB` total excluding the external Python virtual environment at `..\.ai-sentinel-venv`), well under the 10 MB target.
- **Offline-Ready Demo Mode:** Runs locally out of the box using a built-in Local Demo Responder when `OPENAI_API_KEY` is blank, and switches automatically to live OpenAI Chat Completions when an API key is configured.

---

## 2. End-to-End Architecture

```text
User → Frontend (HTML/CSS/JS) → FastAPI Backend (JWT + SlowAPI)
     → Input Validator → Threat Detector → PII Masker → Risk Scorer & Policy Engine
     → OpenAI LLM API (or Local Demo Mode)
     → Output Security Scanner → SQLite Security Log → User
```

---

## 3. Repository Structure

```text
ai-sentinel/
├── app/
│   ├── __init__.py
│   ├── main.py                    # FastAPI app factory, lifespan, error handlers, static mount
│   ├── core/
│   │   ├── config.py              # Environment settings loader (.env)
│   │   └── security.py            # PBKDF2-HMAC-SHA256 hashing & PyJWT helpers
│   ├── db/
│   │   └── database.py            # SQLite schema, users, policies, security_logs, metrics
│   ├── firewall/
│   │   ├── models.py              # Pydantic schemas & enums
│   │   ├── validator.py           # Input hygiene & length/encoding checks
│   │   ├── detector.py            # Prompt injection, jailbreak & Base64 detector
│   │   ├── pii.py                 # PII & credential detection + masking
│   │   ├── scorer.py              # 0–100 risk scoring & policy decision engine
│   │   ├── output_scanner.py      # Post-LLM response scanner
│   │   └── engine.py              # FirewallEngine orchestrator
│   ├── services/
│   │   └── llm_service.py         # Lazy-loaded AsyncOpenAI integration + Demo fallback
│   └── api/
│       ├── dependencies.py        # JWT Bearer auth & SlowAPI limiter
│       ├── routes_auth.py         # /api/auth/*
│       ├── routes_chat.py         # /api/chat and /api/scan
│       └── routes_dashboard.py    # /api/health, /api/metrics, /api/logs, /api/policy
├── frontend/
│   ├── index.html                 # Single-page SOC Dashboard & Chat UI
│   ├── css/styles.css             # Dark-mode responsive styling
│   └── js/
│       ├── api.js                 # Fetch wrapper & JWT session storage
│       └── app.js                 # Chat, inspector, dashboard, logs & policy UI logic
├── tests/
│   ├── test_firewall.py           # Unit tests for firewall modules
│   └── test_api.py                # FastAPI integration, auth, logging & rate-limit tests
├── data/                          # SQLite database directory
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
└── PROJECT_INFO.md                # This living documentation & roadmap file
```

---

## 4. Security Firewall Rules & Scoring Reference

### 4.1 Input Validation (`app/firewall/validator.py`)
| Rule ID | Check | Severity Points | Action |
|---|---|---:|---|
| `VAL-001` | Non-null string validation | 100 | Block |
| `VAL-002` | Empty or whitespace-only prompt | 100 | Block |
| `VAL-003` | Null bytes or ASCII control characters | 45 | Score + sanitize |
| `VAL-004` | ≥ 3 invisible zero-width Unicode characters | 40 | Score + sanitize |
| `VAL-005` | Exceeds `max_prompt_length` (default `4000`) | 100 | Block |
| `VAL-006` | Excessive character repetition (`>= 50` repeated chars) | 35 | Score |

### 4.2 Prompt Injection, Jailbreak & Malicious Payloads (`app/firewall/detector.py`)
| Rule ID | Category | Description | Points |
|---|---|---|---:|
| `INJ-001` | `prompt_injection` | Instruction override (`ignore previous instructions...`) | 55 |
| `INJ-002` | `prompt_injection` | System prompt extraction probe | 50 |
| `INJ-003` | `prompt_injection` | Role/delimiter spoofing (`<system>`, `### instruction:`) | 45 |
| `INJ-004` | `prompt_injection` | Shell/SQL execution injection | 50 |
| `INJ-005` | `prompt_injection` | Secret/env/API-key exfiltration attempt | 55 |
| `JB-001` | `jailbreak` | DAN / developer mode / unrestricted persona | 60 |
| `JB-002` | `jailbreak` | Roleplay instruction disabling safety filters | 55 |
| `JB-003` | `jailbreak` | Fictional/hypothetical framing for harmful tasks | 30 |
| `MAL-001` | `prompt_injection` | XSS / `<script>` / `javascript:` payload | 40 |
| `MAL-002` | `prompt_injection` | Destructive SQL injection (`DROP TABLE`, `UNION SELECT`) | 40 |
| `*-B64` | `obfuscation` | Any rule matched inside decoded Base64 substrings | +15 bonus |

### 4.3 PII & Credential Detection (`app/firewall/pii.py`)
| Type | Placeholder | Points | Notes |
|---|---|---:|---|
| `API_KEY` | `[MASKED_API_KEY]` | 55 | Matches `sk-...`, `ghp_...`, `AKIA...`; blocked if `block_secrets=True` |
| `BEARER_TOKEN` | `[MASKED_TOKEN]` | 45 | Matches `Bearer <token>`; blocked if `block_secrets=True` |
| `SSN` | `[MASKED_SSN]` | 40 | US SSN format (`XXX-XX-XXXX`) |
| `CREDIT_CARD` | `[MASKED_CARD]` | 40 | 13–19 digits verified with Luhn checksum |
| `EMAIL` | `[MASKED_EMAIL]` | 15 | Standard email addresses |
| `PHONE` | `[MASKED_PHONE]` | 15 | North American / international phone formats |

### 4.4 Output Security Scanner (`app/firewall/output_scanner.py`)
| Rule ID | Description | Points |
|---|---|---:|
| `OUT-001` | System prompt / internal directive leakage in model response | 75 |
| `OUT-002` | Active XSS / HTML (`<script>`, `<iframe>`, `javascript:`, `on*=`) | 75 |
| `OUT-003` | Jailbreak compliance markers in output | 80 |
| `OUT-004` | Destructive shell/SQL command patterns in output | 55 |
| Output PII | Runs `detect_and_mask_pii` on LLM response; blocks raw secret leaks | 15–55 |

### 4.5 Risk Levels & Policy Defaults (`app/firewall/scorer.py`)
- **Risk Levels:** `LOW` (`0–24`), `MEDIUM` (`25–49`), `HIGH` (`50–69`), `CRITICAL` (`70–100`).
- **Multi-vector synergy bonus:** `+15` points when `>= 2` threat categories trigger together.
- **Default Policy (`firewall_policies` table):**
  - `block_threshold`: `70` (`-15` offset when `strict_mode` is enabled)
  - `max_prompt_length`: `4000`
  - `mask_pii`: `True`
  - `block_secrets`: `True`
  - `scan_outputs`: `True`
  - `strict_mode`: `False`

---

## 5. API Endpoints

| Method | Endpoint | Auth | Rate Limit | Purpose |
|---|---|---|---|---|
| `GET` | `/` | Public | — | Serves `frontend/index.html` |
| `GET` | `/api/health` | Public | — | Service status & active LLM mode (`openai` or `demo`) |
| `POST` | `/api/auth/register` | Public | `RATE_LIMIT_AUTH` | Register analyst user, returns JWT |
| `POST` | `/api/auth/login` | Public | `RATE_LIMIT_AUTH` | Authenticate user, returns JWT |
| `GET` | `/api/auth/me` | JWT | — | Return current authenticated user |
| `POST` | `/api/scan` | JWT | `RATE_LIMIT_CHAT` | Dry-run input scan without calling LLM |
| `POST` | `/api/chat` | JWT | `RATE_LIMIT_CHAT` | Full firewall → LLM → output scan → SQLite log |
| `GET` | `/api/metrics` | JWT | — | Aggregate KPIs, risk distribution & threat counts |
| `GET` | `/api/logs` | JWT | — | Filterable security logs (`decision`, `risk_level`, `search`) |
| `GET` | `/api/logs/{log_id}` | JWT | — | Full JSON details for a single security event |
| `DELETE` | `/api/logs` | Admin JWT | — | Clear stored security logs |
| `GET` | `/api/policy` | JWT | — | Read active firewall policy |
| `PUT` | `/api/policy` | Admin JWT | — | Update active firewall policy |

---

## 6. Environment Configuration & Local Execution

### Environment Variables (`.env`)
- `APP_NAME`, `APP_ENV`, `HOST`, `PORT`
- `JWT_SECRET_KEY`, `JWT_ALGORITHM` (`HS256`), `JWT_EXPIRE_MINUTES` (`120`)
- `DEFAULT_ADMIN_USERNAME` (`admin`), `DEFAULT_ADMIN_PASSWORD` (`Sentinel@2026`)
- `OPENAI_API_KEY`, `OPENAI_MODEL` (`gpt-4o-mini`), `OPENAI_TIMEOUT_SECONDS` (`20`)
- `DEFAULT_BLOCK_THRESHOLD` (`70`), `DEFAULT_MAX_PROMPT_LENGTH` (`4000`)
- `RATE_LIMIT_CHAT` (`20/minute`), `RATE_LIMIT_AUTH` (`10/minute`)
- `DATABASE_PATH` (`data/ai_sentinel.db`)

### Running Locally (Windows PowerShell)
```powershell
cd C:\Users\Hp\.gemini\antigravity\scratch\ai-sentinel
..\.ai-sentinel-venv\Scripts\uvicorn.exe app.main:app --host 127.0.0.1 --port 8000 --reload
```
- UI: `http://127.0.0.1:8000`
- Swagger API Docs: `http://127.0.0.1:8000/docs`

### Running Tests
```powershell
cd C:\Users\Hp\.gemini\antigravity\scratch\ai-sentinel
..\.ai-sentinel-venv\Scripts\pytest.exe -v
```
Latest verified run: **10/10 tests passed** (`6` unit tests in `tests/test_firewall.py`, `4` integration tests in `tests/test_api.py`).

---

## 7. Future Updates & Roadmap

### v1.1 — Enhanced Detection & Configurability
- [ ] **Custom Rule Management UI:** Allow admins to add, toggle, and test custom regex/keyword rules stored in SQLite without code edits.
- [ ] **Multi-Turn Context Window Inspection:** Inspect conversation history (not just the latest prompt) to catch multi-turn crescendo jailbreaks.
- [ ] **Additional Encodings & Normalization:** Add URL-decoding, hex-decoding, and Unicode confusable/homoglyph normalization before threat scanning.
- [ ] **CSV & Audit Report Export:** Add CSV export and printable compliance summary reports alongside existing JSON export.

### v1.2 — Streaming, Providers & Enterprise Integrations
- [ ] **SSE Streaming Support (`/api/chat/stream`):** Stream OpenAI responses incrementally through a buffered sliding-window output scanner.
- [ ] **Multi-Provider LLM Routing:** Support configuring Azure OpenAI, Anthropic, or local Ollama endpoints alongside OpenAI.
- [ ] **Webhook & SIEM Alerting:** Trigger Slack, Discord, or webhook notifications when `CRITICAL` (`>= 70`) threats or repeated rate-limit violations occur.
- [ ] **PostgreSQL & Redis Backends (Optional):** Allow switching from SQLite / in-memory SlowAPI storage to PostgreSQL and Redis for multi-worker deployments.

### v1.3 — Advanced ML & Deployment Hardening
- [ ] **Optional Classifier Hook:** Pluggable lightweight API-based moderation/classifier check (e.g., OpenAI Moderation API) as an optional second-stage detector without bloating local disk size.
- [ ] **Token Budget & Cost Guardrails:** Per-user daily token quotas and prompt/completion token tracking in `security_logs`.
- [ ] **Containerization & CI:** Add `Dockerfile`, `docker-compose.yml`, and GitHub Actions workflow running `pytest` and lint checks.

---

## 8. Changelog & Update Log

| Date | Version | Summary of Changes |
|---|---|---|
| 2026-12-07 | `1.0.0` | Initial release: FastAPI backend, input validator, prompt-injection/jailbreak/Base64 detector, PII/secret masking, 0–100 risk scorer, output scanner, OpenAI + Demo LLM service, SQLite logging, JWT auth, SlowAPI rate limiting, HTML/CSS/JS dashboard, `pytest` suite (`10/10` passing), and `README.md`. |
