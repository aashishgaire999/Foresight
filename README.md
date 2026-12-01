# Foresight

**See the skill gap before it becomes a business problem.**

🥉 3rd place, Southwest MN Hacks 2026 · [Live demo](https://skillspulse-backend.vercel.app) · [Devpost](https://devpost.com/software/foresight-4dwhsb)

![Foresight workforce overview](docs/screenshot.jpg)

Foresight shows leaders which critical skills depend on one person, what happens if that person leaves, and who inside the company could step in. It turns a company's strategy into future skill targets with Gemini, then plans the training to close each gap.

## Why we built it

Foresight was our entry at Southwest MN Hacks 2026. Our team of four had three prompts to choose from, and we picked the one about workforce risk: which skills in a company live in one person's head, and what breaks when that person leaves. It shows those risks for each team, lets you remove someone to see the impact, and ranks who inside the company could step in. We placed 3rd. I wrote the code, and the team shaped the idea and the product decisions with me.

## What it does
- **Workforce overview:** readiness score, capability coverage and single-point knowledge risks per team.
- **Stress test:** remove an employee and see readiness, coverage and estimated downtime cost change.
- **Talent match:** ranks internal backups by skill fit, adjacent skills, evidence, growth rate and career interest.
- **Talent plans:** turns a gap into a tracked plan with an estimated time to readiness.
- **AI features (Gemini):** translate a written strategy into future skill targets, suggest skill updates from work evidence, and check that an uploaded file is workforce data before importing it.

## Stack
FastAPI (Python) · Gemini API · vanilla JavaScript frontend · pytest · Vercel

## How it is built
- The live app (`app/static/index.html`) is a self-contained frontend with its own tested calculation engine.
- The FastAPI server (`app/main.py`) serves the app and runs the three Gemini calls. Gemini calls retry on quota and transient errors and never return raw errors to the browser.
- `app/engine.py` is a unit-tested Python version of the readiness math, documented below.

## Run locally
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
Open http://127.0.0.1:8000. API docs at `/docs`, health check at `/health`. Copy `.env.example` and set `GEMINI_API_KEY` before using the AI features.

```bash
pytest -q
```
The tests also run on every push and pull request with GitHub Actions.

## The math (`app/engine.py`)

#### 1. Effective skill

`effective_skill = raw_skill × confidence_factor × freshness_factor`

- raw skill: 0–5
- confidence factor: maps evidence confidence 0–1 into 0.70–1.00
- freshness factor:
  - <=90 days: 1.00
  - <=180 days: 0.93
  - <=365 days: 0.84
  - older: 0.70

#### 2. Capability coverage

Coverage deliberately combines two signals:

`coverage = 70% × qualified_depth + 30% × top_team_proficiency`

Where:

- `qualified_depth = qualified_people / required_experts`, capped at 100%
- a qualified person has effective proficiency >=90% of the target
- `top_team_proficiency` is the average readiness ratio of the strongest `required_experts` people

This prevents a crowd of partially skilled employees from making a critical capability look fully covered, while still recognizing developable internal talent.

#### 3. Workforce readiness

`readiness = weighted average of capability coverage`

Weights are explicit in `app/data.py` and sum to 1.

#### 4. Single-point knowledge risk

A critical/high skill is a single-point risk when <=1 employee has effective proficiency >=90% of the required target.

#### 5. Succession coverage

Percent of critical/high skills with at least 2 employees at >=90% of the target.

#### 6. Backup / Talent Match

- 45% exact target skill fit
- 20% adjacent skill fit
- 15% evidence confidence
- 10% observed growth rate
- 10% career-interest alignment (matched against an explicit per-skill `related_keywords` list — see `app/data.py`)

#### 7. Time to readiness

`months = skill_gap / observed_skill_growth_points_per_month`

Then converted to weeks. This is an estimate, not a promise.

#### 8. Financial exposure

`estimated exposure = expert-equivalent coverage gap × downtime cost/day × recovery days`

This is dimensionally correct and uses editable business assumptions. It is a scenario estimate, not an accounting loss.

## API

- `GET /` — serves the frontend
- `GET /health`
- `POST /api/strategy/analyze` — Gemini call, translates a strategy into future skill targets
- `POST /api/skills/suggest` — Gemini call, proposes a skill-score update from evidence text
- `POST /api/data/validate` — Gemini call, classifies uploaded file content as workforce-related or not before Connect Your Data imports anything

## Known gaps
The Python engine and the frontend engine use slightly different coverage formulas (70/30 blend vs. top-N average). Unifying them was deferred during the hackathon because no live number depends on the Python version.
