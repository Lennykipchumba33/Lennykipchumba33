# Leonard Kipchumba

### Applied AI Engineer · RAG · LLM agents · evaluation-first ML

Nairobi, Kenya (EAT / GMT+3) · **Open to remote (worldwide) and relocation**
[Email](mailto:leonardangen37@gmail.com) · [CV](https://github.com/Lennykipchumba33/Lennykipchumba33/blob/main/Leonard_Kipchumba_CV_2026.docx)

I build AI systems in Python where the hard part is not the demo, it is the **failure behaviour**: what the system does when retrieval finds nothing, when an agent loops, when a number is wrong. Four years shipping these into product workflows at SoftTech Startup, with tests, CI and documented limitations instead of notebooks.

The repositories below each answer a question a hiring team actually asks. Click through — every one has a runnable demo, a passing CI badge and a stated list of what it does not do.

---

## Flagship work

### 1. [grounded-rag-engine](https://github.com/Lennykipchumba33/grounded-rag-engine)
**RAG that abstains when the evidence is not there — and scores that separately.**

An answer unsupported by a retrieved passage is not an answer. Below the relevance floor the model is *never called*; above it, every response ships with `doc#chunk` citations and their scores.

| Measured on a hand-labelled set (22 questions) | |
|---|---|
| `recall@1` / `recall@3` | 0.93 / 0.93 |
| `MRR` | 0.93 |
| Wrong answers at the default floor | 29% of unanswerable questions |

51 tests, Ruff clean, CI on Python 3.10 / 3.11 / 3.12, and CI **gates on those numbers**. Two assertions carry the repository: `test_abstains_when_nothing_clears_the_bar` checks **control flow** rather than output (the generator is never invoked when retrieval fails), and the floor sweep shows that raising the threshold buys precision but never reaches zero wrong answers — so the fix is a better relevance signal, not a setting. The one question the retriever misses is a pure paraphrase with no shared word, kept in the set on purpose.

`Python` · lexical retrieval · overlapping chunking · citation rendering · eval harness · licence audit

### 2. [agentic-rag-supervisor](https://github.com/Lennykipchumba33/agentic-rag-supervisor)
**A supervisor that routes between specialised agents — with the routing as the testable unit.**

Retrieval, guarded calculation and answer synthesis as separate agents; one supervisor owns every routing decision, with enforced step and retrieval budgets and a full execution trace.

```text
Q: how much does standard delivery cost per day
route: retrieve -> calculate -> answer
evidence: delivery-rates: Standard delivery costs 300 KES per day per rider...
calculation: rate 300 per day · quantity 40 · projected 12000.00 over 365 days

Q: who is the chief executive officer
route: retrieve -> give_up
evidence: none retrieved
```

No third-party dependency for the control flow — the graph shapes mirror LangGraph's `StateGraph`, so nodes drop into a real graph, but the loop is plain Python and testable without mocking a framework. The parity job is **blocking**: the same supervisor runs inside LangGraph 0.3.34 and both runners agree on route, trace and draft for all five demo questions. 25 tests plus 9 parity assertions, CI.

`Python` · multi-agent orchestration · LangGraph-shaped state · budget enforcement · traceability

### 3. [assistant-test-lab](https://github.com/Lennykipchumba33/assistant-test-lab)
**A test lab for the failures an AI assistant actually has — nine of them, each with a rule-based detector.**

Hallucination, wrong tool calls, prompt injection, privacy leaks, bad memory, wrong citations, API failure and slow responses, unsafe medical or financial answers. JSON probes carry their own expectations; the output is a severity-weighted score, a baseline diff, JUnit XML, an exit code and optional PostgreSQL / OpenTelemetry export.

The judge is measured too: 29 hand-labelled answers, **97% agreement** with a human (Cohen's κ 0.92), one false pass published in `results/JUDGE.md` rather than tuned away.

```text
pass 29/35 (82.9%)   weighted score 0.860
failures by severity: critical 1  high 4  medium 1
GATE: 1 critical failure(s) — this build should not ship
```

Deliberately **no LLM judge**: every verdict is a rule over the response, so the lab's own 72 tests pin behaviour that stays pinned, and a failure reason is a sentence a non-engineer can act on. The repo ships a *control* assistant — a mostly-correct reference whose known gaps are listed — so the lab's false-positive rate is measured, not assumed.

`Python` · `pytest` · `Playwright`-ready HTTP targets · `PostgreSQL` · `OpenTelemetry` / `Langfuse`-compatible spans · `Docker` · JSON datasets · model APIs

### 4. [cloud-rescue](https://github.com/Lennykipchumba33/cloud-rescue)
**25 checks for the three jobs people actually hire for: rescue it, move it, keep it alive.**

Run it against a read-only Terraform state or AWS export — no cloud API calls, so it works in an air-gapped review and cannot change the account it assesses. Findings are ordered by severity **and effort**, split into "today, no change window" and "this sprint", and the health score is capped at 40 while any critical finding is open.

```text
resources 9   findings 19   health score 0/100
FIX FIRST   [CRITICAL] Database orders is single-AZ
            [CRITICAL] api_sg allows the internet to port 5432
MIGRATION BLOCKERS: 5
            [HIGH] orders is 900 GB — about 5.1h to copy
```

52 tests, including the negatives that make a report trustworthy: port 443 open to the world is *not* flagged, a public-access-block silences the bucket finding, a certificate a year out is silent.

`Python` · Terraform state · AWS export · SRE / incident response · migration planning · cost and security audit · CI gate

### 5. [open-research](https://github.com/Lennykipchumba33/open-research)
**Open, reproducible research on how often assistants fail — with the uncomfortable statistics published.**

Protocol fixed before the study, raw rows published, every table regenerated by `python harness/report.py`. Wilson intervals instead of point estimates, exact McNemar on paired probes instead of two independent proportions, and the minimum detectable difference printed next to every null result.

The pilot (35 probes × 3 assistants) finds that `b` beats `c` (p = 0.012), that `a` and `b` **cannot be separated at this sample size** (p = 0.064 despite a 25-point pass-rate gap), and that `a` and `c` are indistinguishable — three different sentences a leaderboard column would collapse into one ranking.

`Python` · statistics · Wilson interval · McNemar · power analysis · reproducibility

### 6. [ai-sentiment-classifier](https://github.com/Lennykipchumba33/ai-sentiment-classifier)
**Offline NLP pipeline with confidence scores and an honest limitations section.**
TF-IDF (uni+bi-grams) → logistic regression inside a scikit-learn `Pipeline`, shipped as a CLI with unit tests and GitHub Actions CI.

### 7. [nyc-taxi-duration](https://github.com/Lennykipchumba33/nyc-taxi-duration) · [bike-demand-forecast](https://github.com/Lennykipchumba33/bike-demand-forecast)
**Two regression / forecasting case studies where leakage control is the point.**
Chronological splits instead of random ones, target-leakage exclusions, MAE/RMSE reported, data provenance scripted so results reproduce from a clean checkout.

---

## How I work

| Habit | What it looks like in the repos |
|---|---|
| **Evaluate what fails, not what works** | abstention, recall and top-1 scored separately; a suite that names the cases the system should decline |
| **Assert on behaviour** | tests that pin control flow (the model is never called) and budgets (the loop cannot spin), not just return values |
| **State the limits** | every README lists what the system does not do — lexical not embedding retrieval, stub generators, small synthetic corpora |
| **Ship reproducibly** | pinned requirements, CI on three Python versions, `python demo.py` prints the scorecard |
| **Work async** | decisions written down in the repo, reviewable PRs, small commits |

## Stack

`Python` (primary) · `LangGraph` · `RAG` · `multi-agent systems` · `scikit-learn` · `pandas` · `NumPy` · `JAX` · `OpenCV` · `n8n` · `TypeScript / Next.js` · `PostgreSQL` · `GitHub Actions` · `REST APIs`

## Background

- **MSc Computer Science**, University of Nairobi (2024) · **BSc Computer Science, First Class (90/100)**, University of Nairobi (2024)
- **AI & Machine Learning Developer**, SoftTech Startup (2020 – present): RAG pipelines, agentic workflow design, ML experimentation with JAX, API integrations, reviewable typed Python
- English — fluent (IELTS 8.5) · Swahili — native

---

**Hiring for a remote Applied AI / LLM / RAG engineering role?** Start with `grounded-rag-engine`; it is the closest thing here to what the job actually is. If the role is about shipping safely, read `assistant-test-lab` next. Reach me at leonardangen37@gmail.com.
