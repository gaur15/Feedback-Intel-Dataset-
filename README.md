# Feedback Intelligence: LLM triage with evaluation and an automation workflow

Turns raw customer feedback into a **category** (bug / feature request / pricing / praise / how-to)
and an **urgent** flag, then routes it automatically (urgent -> Slack, everything -> a log sheet).

The point of the project is not "I called an LLM". It is **measuring** whether the LLM is better than a
simple baseline, and wiring it into a workflow someone could actually use.

## What's inside
| Part | File | What it shows |
|---|---|---|
| LLM classifier | `app/classify.py` | Claude API call, JSON output parsing/validation, retries, safe fallback |
| Prompt versions | `prompts/v1.txt`, `v2.txt` | Prompt iteration: v2 adds definitions, rules and examples |
| Baseline | `app/classify.py` | Keyword rules to compare against |
| Evaluation | `eval/evaluate.py` | 70 hand-labelled examples; accuracy, macro-F1, urgent precision/recall, latency, tokens, error analysis |
| API / webhook | `app/api.py` | `POST /feedback` returns category, urgent flag, and a route |
| Workflow | `workflows/n8n_feedback_triage.json` | Webhook -> LLM API -> IF urgent -> Slack + Google Sheet |
| Tests | `tests/` | JSON parsing, urgent rule, API route |

## Run it
```bash
pip install -r requirements.txt
python -m eval.evaluate                 # baseline only (no key needed)
export ANTHROPIC_API_KEY=...            # add your key to also evaluate the LLM (v1 vs v2)
python -m eval.evaluate
pytest -q
uvicorn app.api:app --reload            # http://localhost:8000/docs
```

## Results
Keyword baseline on 70 labelled examples: **68.6% accuracy, macro-F1 0.70**, urgent recall 75%
(it misses messy, keyword-free feedback such as "Every time I hit save the whole page just goes white").

LLM results: **run `python -m eval.evaluate` with your key and paste the table from `eval/results.md` here.**
Do not write numbers you did not produce.

## Using the n8n workflow
1. Import `workflows/n8n_feedback_triage.json` in n8n.
2. Point the HTTP node at your running API; connect Slack and Google Sheets credentials.
3. Test: `curl -X POST <n8n-webhook-url> -H "Content-Type: application/json" -d '{"text":"I was charged twice","source":"email"}'`

(The workflow is a starting template: node versions/credentials may need small adjustments in your n8n version.)

## Limitations
- 70 examples written by me is a small set; the baseline rules were written by me too, so treat both as indicative.
- Single-label classification; real feedback often mixes intents.
- No batch scheduling yet (an Airflow/cron job calling the API would be the next step).
- Add a confidence score and human review for low-confidence items before using in production.
