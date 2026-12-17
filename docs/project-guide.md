# Project guide

[Back to the profile](https://github.com/pushkkal0201-bit/) · [Featured projects](https://github.com/pushkkal0201-bit/#featured-work)

Pick a question to explore the implementation. Each walkthrough links to source files and suggests a check you can try after following the repository’s setup instructions. The diagrams show the main steps. The checks describe expected behavior unless a measured result is explicitly given.

| Repository | Area | Walkthrough |
| :--- | :--- | :--- |
| [Edge Telemetry](https://github.com/pushkkal0201-bit/Edge-telemetry-anomaly-engine-) | Industrial ML | [Detect unusual sensor windows on a CPU.](#edge-telemetry) |
| [CovenantX](https://github.com/pushkkal0201-bit/CovenantX-PayPal) | Delivery review | [Trace a contract clause to a proposed payment.](#covenantx) |
| [SyncCart AI](https://github.com/pushkkal0201-bit/SyncCart-AI) | Retail operations | [Resolve mismatches between shelf activity and customer scans.](#synccart-ai) |
| [Praman](https://github.com/pushkkal0201-bit/Praman) | Document retrieval | [Inspect the source behind a retrieved passage.](#praman) |
| [Auralis Interview Studio](https://github.com/pushkkal0201-bit/auralis-interview-studio) | Interview practice | [Link interview feedback to actual answers.](#auralis-interview-studio) |
| [KavachAI](https://github.com/pushkkal0201-bit/KavachAI) | AI safety | [Separate model output from a moderation decision.](#kavachai) |
| [AadharShila](https://github.com/pushkkal0201-bit/AadharShila) | Decision support | [Reconstruct a simulated mortgage decision.](#aadharshila) |
| [PrepEzy](https://github.com/pushkkal0201-bit/PrepEzy) | Learning tools | [Use prior practice to choose the next interview question.](#prepezy) |
| [Auralis Job Search](https://github.com/pushkkal0201-bit/Auralis_Job_Search) | Career tools | [Take a job posting from discovery through interview preparation.](#auralis-job-search) |
| [TensorTonic Solutions](https://github.com/pushkkal0201-bit/TensorTonic-Solutions) | ML fundamentals | [Work through optimizers and ranking metrics in Python.](#tensortonic-solutions) |

## Edge Telemetry

**How unusual is this window?**

A temporal convolutional autoencoder learns to reconstruct normal windows. Training uses the first 80% of the generated samples to calculate normalization statistics. The remaining windows provide reconstruction errors for calibration. The 99th percentile of those errors becomes the alert threshold.

```mermaid
flowchart LR
  s0["Eight simulated sensor channels"] --> s1["Train on normal windows"] --> s2["Set error threshold"] --> s3["Export ONNX"] --> s4["Score incoming windows"]
```

### Try it

Start the API without model artifacts. Compare `/api/health` with `/api/ready`. The latter should return HTTP 503. Then follow the training and export steps in the repository and check readiness again.

> Bearing wear, cavitation and thermal faults are simulated. A high reconstruction error flags an unusual pattern, but it cannot identify a real fault on its own.

[Repository & setup](https://github.com/pushkkal0201-bit/Edge-telemetry-anomaly-engine-) · [Training](https://github.com/pushkkal0201-bit/Edge-telemetry-anomaly-engine-/blob/main/models/train.py) · [ONNX export](https://github.com/pushkkal0201-bit/Edge-telemetry-anomaly-engine-/blob/main/models/export_onnx.py) · [API](https://github.com/pushkkal0201-bit/Edge-telemetry-anomaly-engine-/blob/main/app/main.py) · [Operations](https://github.com/pushkkal0201-bit/Edge-telemetry-anomaly-engine-/blob/main/docs/OPERATIONS.md) · [Back to index](#project-guide)

## CovenantX

**What changed the amount?**

A sample contract requires 85% statement coverage. A 78% report triggers a USD 500 deduction on a USD 5,000 milestone. The domain code calculates the amount from the clause and measurement. It records a hold when the AI assessment contradicts the measurement or lacks an exact quotation.

```mermaid
flowchart LR
  s0["Agree on terms"] --> s1["Parse evidence"] --> s2["Compare measurements"] --> s3["Check citations"] --> s4["Review proposal"]
```

### Try it

Use the sample contract, submit the vendor fixture and record the client attestation. Choose **Run labeled fixture** in Verification. Settlement studio should show a USD 4,500 proposal.

> The labeled fixture cannot authorize a payment. The checkout integration uses PayPal Sandbox.

[Repository & setup](https://github.com/pushkkal0201-bit/CovenantX-PayPal) · [Report parsers](https://github.com/pushkkal0201-bit/CovenantX-PayPal/blob/main/apps/api/covenantx/artifacts.py) · [Settlement policy](https://github.com/pushkkal0201-bit/CovenantX-PayPal/blob/main/apps/api/covenantx/domain.py) · [API transitions](https://github.com/pushkkal0201-bit/CovenantX-PayPal/blob/main/apps/api/covenantx/main.py) · [Back to index](#project-guide)

## SyncCart AI

**How do you correct a cart without inventing a scan?**

A store operator can inspect the physical and digital carts, view the discrepancy queue and review events for the session. Only discrepancies marked `REVIEW_REQUIRED` enter the resolution flow. An escalation records an operator action so a colleague can inspect the case.

```mermaid
flowchart LR
  s0["Compare carts"] --> s1["Identify discrepancy"] --> s2["Review evidence"] --> s3["Resolve or escalate"]
```

### Try it

Follow `resolve_review` for a missing item. Compare the manual escalation branch with a resolution and inspect the event types. Try tracing a second resolution of the same discrepancy. The state check should reject it.

> A retailer action cannot serve as evidence that the customer scanned a product. The workflow keeps those actions separate.

[Repository & setup](https://github.com/pushkkal0201-bit/SyncCart-AI) · [Review service](https://github.com/pushkkal0201-bit/SyncCart-AI/blob/main/services/api/app/services/store_operations.py) · [Back to index](#project-guide)

## Praman

**Which passage supports the answer?**

The retrieval code combines keyword matches with dense vectors. A cross-encoder reranks candidates against the query. Search results carry source locations and offsets so a reviewer can reopen the passage.

```mermaid
flowchart LR
  s0["Parse documents"] --> s1["Retrieve candidates"] --> s2["Fuse rankings"] --> s3["Rerank excerpts"] --> s4["Inspect sources"]
```

### Try it

After following the setup instructions, run `python benchmark.py` from `apps/api`. The small fixture has four passages and three queries. Compare how the keyword and dense methods handle “How long does restocking take?” when the source uses “replenishment.”

> This is a smoke test. It cannot establish retrieval quality across a larger corpus or verify the truth of a claim.

[Repository & setup](https://github.com/pushkkal0201-bit/Praman) · [Retrieval](https://github.com/pushkkal0201-bit/Praman/blob/main/apps/api/knowledge.py) · [Benchmark](https://github.com/pushkkal0201-bit/Praman/blob/main/apps/api/benchmark.py) · [Back to index](#project-guide)

## Auralis Interview Studio

**How does an interview stay on topic?**

A policy selects competencies using previous turns and available time. The question generator works within that choice. During report validation, the application checks rubric coverage and compares citations against recorded answers.

```mermaid
flowchart LR
  s0["Set rubric"] --> s1["Select competency"] --> s2["Ask question"] --> s3["Record answer"] --> s4["Validate feedback"]
```

### Try it

Trace `target_competency` with one competency already covered. Then inspect `validate_report` with a report that omits a competency. The validator should reject the incomplete report.

> A practice report depends on the recorded conversation. Treat it as coaching feedback.

[Repository & setup](https://github.com/pushkkal0201-bit/auralis-interview-studio) · [Question policy](https://github.com/pushkkal0201-bit/auralis-interview-studio/blob/staging/auralis/app/policy.py) · [Report checks](https://github.com/pushkkal0201-bit/auralis-interview-studio/blob/staging/auralis/app/engine.py) · [Back to index](#project-guide)

## KavachAI

**What happens before calibration?**

The `p0` FastAPI service has two separate routes. `/v1/moderate` returns `REVIEW` directly. `/v1/classify` calls a wrapper that can load a local model from `KAVACH_MODEL_PATH`. Even when that model returns a prediction, the wrapper keeps the decision at `REVIEW`.

```mermaid
flowchart LR
  s0["Validate text"] --> s1["Check classifier"] --> s2["Attach available output"] --> s3["Route for review"]
```

### Try it

Compare classification with and without a configured pipeline. Look for `model_output` in the configured response. The decision should stay unchanged. The health test only checks service identity.

> A model response does not validate a safety policy. False-positive and false-negative rates still need evaluation on held-out prompts.

[Repository & setup](https://github.com/pushkkal0201-bit/KavachAI) · [Routes](https://github.com/pushkkal0201-bit/KavachAI/blob/main/p0/main.py) · [Classifier](https://github.com/pushkkal0201-bit/KavachAI/blob/main/p0/core.py) · [Health test](https://github.com/pushkkal0201-bit/KavachAI/blob/main/p0/test_main.py) · [Back to index](#project-guide)

## AadharShila

**Can rounding hide a policy breach?**

The underwriting engine uses income, obligations and property value to evaluate affordability and loan-to-value rules. The saved policy and supporting evidence let reviewers revisit a decision.

```mermaid
flowchart LR
  s0["Collect evidence"] --> s1["Compute ratios"] --> s2["Apply policy"] --> s3["Save decision snapshot"]
```

### Try it

Read the engine tests for a tiny loan-to-value breach and a mismatch between the bank statement and salary slip. After project setup, run `python -m pytest tests/test_engine.py -q` from the repository root.

> These are simulated decisions. A displayed rounded ratio can conceal a small breach, so the threshold tests use the underlying values.

[Repository & setup](https://github.com/pushkkal0201-bit/AadharShila) · [Engine](https://github.com/pushkkal0201-bit/AadharShila/blob/main/src/aadharshila/engine.py) · [Boundary tests](https://github.com/pushkkal0201-bit/AadharShila/blob/main/tests/test_engine.py) · [Back to index](#project-guide)

## PrepEzy

**What if the learner has no prior submissions?**

The local mock interview uses skill priorities to order questions. A coding question can cite the latest Docker-checked attempt. A project question can reference an inspected commit. The learner chooses whether to explore edge cases, trade-offs or verification.

```mermaid
flowchart LR
  s0["Choose role"] --> s1["Read skill priorities"] --> s2["Select practice evidence"] --> s3["Ask follow-up"]
```

### Try it

Compare a coding-first interview before and after a checked submission. In the first session, the interface should acknowledge the missing evidence. In the second, inspect the cited attempt.

> This single-device application incorporates adapted open-source work, including Cracked. A GitHub marker is context for discussion and does not establish authorship.

[Repository & setup](https://github.com/pushkkal0201-bit/PrepEzy) · [API](https://github.com/pushkkal0201-bit/PrepEzy/blob/main/platform/services/api/app/main.py) · [Interview guide](https://github.com/pushkkal0201-bit/PrepEzy/blob/main/platform/docs/ADAPTIVE_MOCK_INTERVIEWS.md) · [Back to index](#project-guide)

## Auralis Job Search

**Where does a candidate make the decision?**

This job-search workflow collects profile preferences, finds and deduplicates openings, and ranks them against fit criteria. The candidate chooses a role before tailoring the application and preparing for interviews.

```mermaid
flowchart LR
  s0["Set preferences"] --> s1["Find openings"] --> s2["Rank matches"] --> s3["Prepare materials"] --> s4["Track outcomes"]
```

### Try it

Walk through `/setup`, `/scrape` and `/rank` using the repository guide. Inspect the top match against the original posting before preparing an application. Keep personal materials out of public repositories.

> This is a job-search workflow. The separate Interview Studio project handles interview sessions and evidence-linked feedback.

[Repository & setup](https://github.com/pushkkal0201-bit/Auralis_Job_Search) · [Setup](https://github.com/pushkkal0201-bit/Auralis_Job_Search/blob/master/SETUP.md) · [Skill checks](https://github.com/pushkkal0201-bit/Auralis_Job_Search/blob/master/tools/lint_skills.py) · [Back to index](#project-guide)

## TensorTonic Solutions

**What do precision and recall measure?**

Suppose the top three recommendations are A, B and C, while the relevant set is B, C, D and E. Two recommendations are relevant. Precision@3 is 2/3 and recall@3 is 2/4. The same matches produce different scores because the denominators differ.

```mermaid
flowchart LR
  s0["Read the problem"] --> s1["Implement the formula"] --> s2["Test a small case"] --> s3["Compare output"]
```

### Try it

Open the Precision and Recall at K exercise from the solution index. Replace A with D and check that precision rises to 1 and recall rises to 0.75.

> These are individual learning exercises. The repository also indexes Adam, RMSProp and ROC AUC implementations.

[Repository & setup](https://github.com/pushkkal0201-bit/TensorTonic-Solutions) · [Exercise index](https://github.com/pushkkal0201-bit/TensorTonic-Solutions/blob/main/README.md) · [Back to index](#project-guide)
