# Partner Network Performance Operations System

Synthetic-data learning project built in December 2026 to practise the skills in the Finmid Entrepreneur in Residence Intern, Ops Focus job description. It uses invented demo records only, not real company or user data.

## What it does
- Scored partners on activation, volume, quality, responsiveness and compliance signals with transparent weights.
- Segmented partners into grow, support and review groups, each with a clear next action and owner.
- Detected performance drops against rolling baselines and queued investigations before partners churn.
- Reported network health weekly with drivers, risks and decisions needed from leadership.

## Architecture
```mermaid
flowchart LR
  A[Synthetic records] --> B[Validation and scoring]
  B --> C[Ranking and flagging]
  C --> D[Report with monitoring guardrails]
  D --> E[Human review before action]
```

## Run
```bash
python3 main.py
python3 test_main.py
```

## Metrics and monitoring
- Mean score and flagged share tracked per run; drift check compares weekly means.
- Guardrail: flagged cases need human review; scores never trigger action alone.
- Limitations: synthetic data, simple weights, no production integration yet.
