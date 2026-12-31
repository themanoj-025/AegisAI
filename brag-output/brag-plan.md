# AegisAI — Launch Video Plan (`brag-output/brag-plan.md`)

## Concepts Considered
1. **Concept A — "Redacted Before It Leaves"** (Hook: secret key in diff flashes red and snaps to `[REDACTED_SECRET]` on beat 1)
   - Hook: 9/10 | Clarity: 9/10 | Specificity: 10/10 | Visual payoff: 9/10
   - **Selected.** Most unique, immediately visual, and proves real security engineering from `app/services/secrets_redactor.py`.
2. **Concept B — "202 Accepted"** (Hook: webhook storm hitting FastAPI, bursting into Redis RQ)
   - Hook: 7/10 | Clarity: 8/10 | Specificity: 8/10 | Visual payoff: 7/10
3. **Concept C — "No Hallucinated Warnings"** (Hook: LLM JSON finding side-by-side with diff line check)
   - Hook: 8/10 | Clarity: 7/10 | Specificity: 9/10 | Visual payoff: 7/10

## Specs
- **Duration:** 22 seconds (`1,320` frames at `60 fps`)
- **Tempo:** `120 BPM` (`2 beats/sec`, `30 frames/beat`, `120 frames/bar`)
- **Key:** D minor (sleek, technical, restrained)
- **Tone:** `polished` — crisp, high-contrast security engineering aesthetic
- **Master Resolutions:** `3840×2160` (landscape), `2160×3840` (vertical, safe area y 13%–80%), `2160×2160` (square), all at `60 fps`

## Beat Grid & Shot List (22s = 1,320 frames)

| Shot | Frames | Time | Scale | Visual / On-Screen Action | Camera Move | Transition | On-Screen Text | Sound |
|---|---:|---:|---|---|---|---|---|---|
| **1. Hook** | 0–120 | 0.0–2.0s | Close | PR diff line shows a fake AWS key (`AKIAEXAMPLE000000000`) & API key; laser scan sweeps across and snaps them to `[REDACTED_SECRET]` | Push-in 4% | Hard cut on beat 4 | `[REDACTED_SECRET]` | Crisp sub-bass hit + digital shutter tick |
| **2. Reveal** | 120–300 | 2.0–5.0s | Wide | AegisAI wordmark + shield badge settles above live architecture strip (`Webhook → Redis RQ → Redact → LLM → PR`) | Slight 2.5D tilt settling flat | Mask wipe down | **AegisAI** · Automated PR Security Review | Warm synth chord in Dm + soft kick |
| **3. Webhook & Queue** | 300–540 | 5.0–9.0s | Medium | Real `POST /api/v1/webhooks/github` card verifies `X-Hub-Signature-256` HMAC-SHA256, returns `202 Accepted`, enqueues job on Redis RQ with retry/DLQ lane | Pan left→right along pipeline | Staggered slide | `HMAC-SHA256 Verified` · `202 Accepted` | Beat-synced hi-hat pulse + soft chime |
| **4. Hybrid Review** | 540–840 | 9.0–14.0s | Close | Split diff + JSON output from `app/agents/security_agent.py` (Claude Sonnet / GPT-4o); `_verify_line_hint()` checks the exact line green (`✓ verified`) | Push-in to JSON finding | Shared-element morph | `Claude / GPT-4o` · `Line-Hint Verified` | Bass groove + subtle key clicks |
| **5. Line-Anchored PR** | 840–1080 | 14.0–18.0s | Medium | Findings (`critical` / `high` / `medium`) attach directly onto offending PR lines with concrete fix recommendations | Pull-back to full PR view | Clean dip cut | `Line-Anchored Comments Before Merge` | Rising arpeggio |
| **6. Payoff** | 1080–1140 | 18.0–19.0s | Wide | Full system view: 0 secrets leaked, `195 tests`, Prometheus + OpenTelemetry telemetry pulse | Slow 12° orbit settling flat | Snap cut | `Zero Leaked Secrets.` | Full chord drop |
| **7. End Card** | 1140–1320 | 19.0–22.0s | Wide | Held still: **AegisAI**, `git clone https://github.com/themanoj-025/AegisAI.git`, MIT License | Locked static | Fade to hold | **AegisAI** · `github.com/themanoj-025/AegisAI` | Reverb tail fading out |

## Safety & Fictional Data Note
All webhook payloads, PR diffs, and secret strings shown in the video will be **fictional stand-ins** (e.g., `AKIAEXAMPLE000000000`, `demo/payments-api`), never real credentials or private data.
