# AegisAI — Repository Analysis (`brag-output/analysis.md`)

## One-Sentence Summary
AegisAI is an automated GitHub Pull Request security reviewer that verifies webhooks, redacts secrets, analyzes diffs with Claude/GPT-4o, and posts line-anchored review comments before merge.

## Who It Is For & The Pain It Removes
- **Audience:** Developers, DevSecOps engineers, and engineering teams using GitHub PRs.
- **Pain removed:** Manual security reviews are slow, inconsistent, and miss subtle vulnerabilities or leaked credentials until after code is merged; sending raw diffs to external LLMs risks leaking secrets.

## Real Flow (Entry → Key Action → Result)
1. **Entry:** GitHub sends a `pull_request` webhook to `POST /api/v1/webhooks/github` (`app/main.py`). Signature is verified via HMAC-SHA256 in constant time, rate-limited with SlowAPI, and acknowledged with `202 Accepted`.
2. **Key Action:** A background RQ worker (`worker.py` → `app/workers/review_worker.py`) clones the PR branch into an isolated temp workspace, filters noise files (`app/services/diff_extractor.py`), scrubs credentials (`app/services/secrets_redactor.py`), and runs the hybrid security agent (`app/agents/security_agent.py`) calling Claude (`claude-sonnet-4-20250514`) or OpenAI (`gpt-4o`).
3. **Result:** Structured, severity-ranked findings (`critical`/`high`/`medium`/`low` in code; `blocking`/`warning`/`nit` in README) are verified against the actual diff via `_verify_line_hint()` (hallucination guard) and posted as line-anchored comments on the GitHub PR (`app/services/github_reviewer.py`).

## Three Most Visual Moments & Single Best "Wow"
1. **Live Secret Redaction:** Raw `AKIA...` / `-----BEGIN RSA PRIVATE KEY-----` / `api_key = "..."` in a PR diff instantly scrubbing into `[REDACTED_SECRET]` before leaving the worker.
2. **Hallucination-Guarded Finding Card:** JSON finding from Claude/GPT-4o checked against the literal diff line (`_verify_line_hint`) and anchored directly onto the offending PR line.
3. **Webhook → Queue → DLQ Resilience:** `POST /api/v1/webhooks/github` returning `202 Accepted` in milliseconds while jobs flow through Redis RQ → retry queue → Dead Letter Queue.
- **Single best "wow":** The secret-redaction + line-anchored vulnerability scan turning a risky PR diff into a clean, redacted, verified security review in one continuous motion.

## Visual Identity (From Code / Repo)
AegisAI is a headless API/backend service (no frontend CSS/theme tokens). Its visual language is derived from GitHub Dark & its README badges:
- **Colors:**
  - Background: `#0d1117` (GitHub Dark canvas)
  - Surface / Panel: `#161b22` with `#30363d` border
  - Primary Accent: `#3776AB` / `#2f81f7` (Python / AegisAI Blue from README badges)
  - Secondary Accent: `#009688` (FastAPI teal from README badge)
  - Danger / Critical / Redis: `#DC382D` / `#f85149`
  - Verified / Passing: `#2ea043` / `#3fb950`
  - Text Primary: `#e6edf3`, Muted: `#8b949e`
- **Fonts:** System monospace (`JetBrains Mono`, `Fira Code`, `Consolas`, monospace) for diffs, JSON, HTTP logs; clean geometric sans (`Inter`, `Segoe UI`, system-ui) for headlines.
- **Radii / Shadows:** `8px–12px` card radius, `1px` crisp borders, subtle dark drop shadows.

## Provable Claims (With File Evidence)
- HMAC-SHA256 webhook verification with `202 Accepted` → `app/main.py`
- Redis RQ background queue with retry backoff & Dead Letter Queue → `app/services/webhook_retry.py`, `worker.py`
- Regex secret redaction for private keys, AWS `AKIA` keys, API keys, and sensitive assignments → `app/services/secrets_redactor.py`
- Hybrid security review agent with Claude (`claude-sonnet-4-20250514`) and GPT-4o (`gpt-4o`) → `app/agents/security_agent.py`, `README.md`
- Hallucination guard checking `line_hint` against actual diff → `app/agents/security_agent.py` (`_verify_line_hint`)
- Prometheus metrics & OpenTelemetry tracing hooks → `app/main.py`
- 195 collected automated tests → `README.md`, `tests/`

## Unfinished / Do Not Show
- `README.md` notes a TODO for a real PR review screenshot (`docs/assets/pr-review.png`). Do not claim an existing screenshot or fabricate production customer metrics.
- Prototype portfolio project — frame as an engineering showcase, not an accredited SAST product.
- Note minor mismatch: `README.md` mentions `blocking`/`warning`/`nit` while `app/agents/security_agent.py` outputs `critical | high | medium | low`. Use the exact JSON schema from `security_agent.py` in code shots.
