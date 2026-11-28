# Leonard Kipchumba

### Applied AI Engineer · RAG · LLM agents · evaluation-first ML

Nairobi, Kenya (EAT / GMT+3) · **Open to remote (worldwide) and relocation**
[Email](mailto:leonardangen37@gmail.com) · [CV](https://github.com/Lennykipchumba33/Lennykipchumba33/blob/main/Leonard_Kipchumba_CV_2026.pdf)

I build AI systems in Python where the hard part is not the demo, it is the **failure behaviour**: what the system does when retrieval finds nothing, when an agent loops, when a number is wrong. Four years shipping these into product workflows at SoftTech Startup, with tests, CI and documented limitations instead of notebooks.

The three repositories below each answer a question a hiring team actually asks. Click through — every one has a runnable demo, a passing CI badge and a stated list of what it does not do.

---

## Flagship work

### 1. [grounded-rag-engine](https://github.com/Lennykipchumba33/grounded-rag-engine)
**RAG that abstains when the evidence is not there — and scores that separately.**

An answer unsupported by a retrieved passage is not an answer. Below the relevance floor the model is *never called*; above it, every response ships with `doc#chunk` citations and their scores.

| Measured on a 5-case suite | |
|---|---|
| `recall` | 1.00 |
| `top1` | 1.00 |
| `abstention` | 1.00 |
| `overall` | 1.00 |

34 tests, Ruff clean, CI on Python 3.10 / 3.11 / 3.12. `test_abstains_when_nothing_clears_the_bar` asserts on **control flow**, not output: the generator is never invoked when retrieval fails. That is the assertion most RAG repos are missing.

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

No third-party dependency for the control flow — the graph shapes mirror LangGraph's `StateGraph`, so nodes drop into a real graph, but the loop is plain Python and testable without mocking a framework. 25 tests, CI.

`Python` · multi-agent orchestration · LangGraph-shaped state · budget enforcement · traceability

### 3. [ai-sentiment-classifier](https://github.com/Lennykipchumba33/ai-sentiment-classifier)
**Offline NLP pipeline with confidence scores and an honest limitations section.**
TF-IDF (uni+bi-grams) → logistic regression inside a scikit-learn `Pipeline`, shipped as a CLI with unit tests and GitHub Actions CI.

### 4. [nyc-taxi-duration](https://github.com/Lennykipchumba33/nyc-taxi-duration) · [bike-demand-forecast](https://github.com/Lennykipchumba33/bike-demand-forecast)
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

**Hiring for a remote Applied AI / LLM / RAG engineering role?** Start with `grounded-rag-engine`; it is the closest thing here to what the job actually is. Reach me at leonardangen37@gmail.com.
