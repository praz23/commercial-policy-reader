# Commercial Policy Reader

One commercial insurance policy, three readers:
- **Business owner**: what the business is covered for, what is not covered, and what it must do to stay covered.
- **Broker / FA**: limits and deductibles by bucket, coverage gaps, contract compliance, renewal plan.
- **Carrier underwriter**: forms, exposures, risk flags, wording issues.

Every fact carries a policy quote that is checked word for word against the policy text.

## Run
1. Copy `.env.example` to `.env` and add your keys (never commit `.env`).
2. `python server.py` serves the app on http://localhost:8000
3. Agent endpoint: `POST /api/chat` with `{"message": "your question"}`, which returns `{"reply": "..."}`

## Reliability
Tested with PRISM by Block Convey ("Test your AI"). Fixes shipped as new agent versions v2 → v6:
knowledge boundary, declining proprietary-database requests, never sharing other customers' data,
regulatory information labelled as public sources up to the training cutoff, and offering alternatives.

Synthetic data only: the sample policy and named insured are fictional.
