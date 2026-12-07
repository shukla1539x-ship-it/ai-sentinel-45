# AI Sentinel — A Security Firewall for LLM Applications

AI Sentinel is a lightweight, modular security firewall that sits between users and Large Language Models (LLMs) to detect prompt injection, block jailbreaks, mask sensitive PII/credentials, enforce risk-based policies, scan outputs, and log security events.

## Architecture

```text
User → Frontend (HTML/CSS/JS) → FastAPI Backend → Security Firewall → OpenAI LLM API → Output Security Scanner → User
```

### Core Capabilities

1. **Input Validation (`app/firewall/validator.py`)**: Rejects empty/oversized prompts, control characters, null bytes, zero-width Unicode smuggling, and excessive repetition.
2. **Prompt Injection & Jailbreak Detection (`app/firewall/detector.py`)**: Detects instruction overrides, system-prompt extraction, delimiter/role spoofing, DAN/unrestricted persona jailbreaks, SQLi/XSS payloads, and Base64-obfuscated attacks.
3. **PII & Secret Masking (`app/firewall/pii.py`)**: Detects and masks emails, phone numbers, SSNs, Luhn-validated credit cards, API keys (`sk-...`, `ghp_...`, `AKIA...`), and Bearer tokens.
4. **Risk Scoring & Policy Enforcement (`app/firewall/scorer.py`)**: Computes a `0–100` risk score (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) and enforces configurable rules (`ALLOWED`, `MASKED`, `BLOCKED`).
5. **Output Security Scanner (`app/firewall/output_scanner.py`)**: Scans LLM responses for leaked PII/credentials, system prompt leakage, XSS payloads, and unsafe commands before returning them.
6. **LLM Integration (`app/services/llm_service.py`)**: Uses the OpenAI Chat Completions API when `OPENAI_API_KEY` is configured, and includes a built-in Local Demo Mode when no API key is set so the full pipeline runs locally.
7. **SQLite Security Logging & Telemetry (`app/db/database.py`)**: Persists users, firewall policies, and security event logs.
8. **JWT Authentication & Rate Limiting (`app/core/security.py`, `app/api/dependencies.py`)**: PBKDF2-HMAC-SHA256 password hashing, JWT Bearer auth (`PyJWT`), and SlowAPI rate limiting.
9. **Security Operations Dashboard (`frontend/`)**: Pure HTML, CSS, and JavaScript UI with Firewall Chat, Live Security Inspector, KPI Dashboard, filterable SQLite logs, and live Policy controls.

## Project Structure

```text
ai-sentinel/
├── app/
│   ├── api/
│   │   ├── dependencies.py
│   │   ├── routes_auth.py
│   │   ├── routes_chat.py
│   │   └── routes_dashboard.py
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── db/
│   │   └── database.py
│   ├── firewall/
│   │   ├── detector.py
│   │   ├── engine.py
│   │   ├── models.py
│   │   ├── output_scanner.py
│   │   ├── pii.py
│   │   ├── scorer.py
│   │   └── validator.py
│   ├── services/
│   │   └── llm_service.py
│   └── main.py
├── frontend/
│   ├── css/styles.css
│   ├── js/api.js
│   ├── js/app.js
│   └── index.html
├── tests/
│   ├── test_api.py
│   └── test_firewall.py
├── data/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Quick Start (Local)

### 1. Create and Activate a Virtual Environment

Keeping the virtual environment outside the repository folder (or gitignored) keeps the `ai-sentinel` project itself compact (< 1 MB).

**Windows (PowerShell):**

```powershell
python -m venv ..\.ai-sentinel-venv
..\.ai-sentinel-venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and adjust settings if needed:

```powershell
Copy-Item .env.example .env
```

- Leave `OPENAI_API_KEY=` blank to run with the built-in **Local Demo Mode**, or set your OpenAI API key for live GPT responses.
- Default seeded admin credentials: `admin` / `Sentinel@2026` (change `DEFAULT_ADMIN_PASSWORD` and `JWT_SECRET_KEY` for production).

### 3. Start the Application

```powershell
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Open **http://127.0.0.1:8000** in your browser.
Interactive API docs are also available at **http://127.0.0.1:8000/docs**.

### 4. Run Automated Tests

```powershell
pytest -v
```
