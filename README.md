<!-- Original animation source: ./pushkkal_green_matrix_ascii_animated.svg -->
<p align="center">
  <img width="100%" src="./assets/matrix-profile.svg" alt="Pushkkal Gupta — AI systems and computer vision · University of Lucknow. Falling green characters form an ASCII portrait." />
</p>

<p align="center">
  <a href="https://pushkkal0201-bit.github.io/my-portfolio/"><strong>Portfolio</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/pushkkal-gupta-1410b6407/"><strong>LinkedIn</strong></a> &nbsp; / &nbsp;
  <a href="https://leetcode.com/u/pushkkal_dev/"><strong>LeetCode</strong></a> &nbsp; / &nbsp;
  <a href="https://medium.com/@pushkkalgupta"><strong>Writing</strong></a> &nbsp; / &nbsp;
  <a href="mailto:pushkkal0201@gmail.com"><strong>Email</strong></a>
</p>

I'm **Pushkkal Gupta**, a second-year computer science student specializing in AI at the **University of Lucknow**. I used Java and OpenCV to turn a pinch into a mouse click. Getting that click to fire exactly once taught me how much of the work happens *after* a model gives you a prediction.

These days I work on retrieval, developer tools and computer vision. I like projects where I can follow a result back to the document, dependency or sensor reading that produced it.

**Currently building** &nbsp; [KavachAI](https://github.com/pushkkal0201-bit/KavachAI) · A content moderation API with a review fallback.  
**Practicing** &nbsp; [ML implementations](https://github.com/pushkkal0201-bit/TensorTonic-Solutions) in Python and [data structures and algorithms](https://leetcode.com/u/pushkkal_dev/) in Java.

[Featured work](#featured-work) &nbsp; / &nbsp; [Run the examples](#run-the-examples) &nbsp; / &nbsp; [More projects](#more-projects) &nbsp; / &nbsp; [Toolkit](#engineering-toolkit)

## Featured work

<a href="https://github.com/pushkkal0201-bit/RAG_Foundry"><img width="100%" src="./assets/rag_foundry-case.svg" alt="RAG_Foundry · SciFact Recall@10 — BM25 78.16%, MiniLM 78.33%, equal-weight hybrid 83.77%" /></a>

### [RAG_Foundry](https://github.com/pushkkal0201-bit/RAG_Foundry) · Can two search methods find better evidence together?

A keyword search can catch an exact scientific term. An embedding search can find a paper that describes the same idea in different words. I maintain an extension of [Pathway Serviette](https://github.com/pathwaycom/serviette) that brings both rankings together and shows how individual terms contributed to a match.

On the **SciFact test set**, equal-weight hybrid retrieval reached **83.77% Recall@10**, up **5.61 percentage points** from BM25 alone. It also beat the adaptive weighting strategy on the same queries, so equal weighting remains the default for hybrid search.

<details>
<summary><strong>Inside the index and evaluation</strong></summary>

- **Indexing.** An inverted index maps terms to document chunks. Copy-on-write updates let readers keep a consistent view while the collection changes.
- **Ranking.** Reciprocal rank fusion combines the positions of candidates from BM25 and MiniLM. This avoids comparing their raw scores directly.
- **Performance.** On 10,000 synthetic chunks, median rare-term lookup fell from about 8.03 ms to 0.013 ms. The index took more time and memory to build. These timings cover keyword lookup only.
- **Evaluation boundary.** Recall measures whether relevant documents appeared in the results. Checking whether an answer faithfully uses those documents is a separate task.

[Hybrid ranking](https://github.com/pushkkal0201-bit/RAG_Foundry/blob/main/serviette/server/hybrid.py) · [Evaluation methodology](https://github.com/pushkkal0201-bit/RAG_Foundry/blob/main/docs/foundry-external-validation.md) · [Project origins](https://github.com/pushkkal0201-bit/RAG_Foundry/blob/main/ATTRIBUTION.md)

</details>

<a href="https://github.com/pushkkal0201-bit/ForgeAI"><img width="100%" src="./assets/forgeai-case.svg" alt="ForgeAI · A change in core.ts affects service.ts and then consumer.test.ts" /></a>

### [ForgeAI](https://github.com/pushkkal0201-bit/ForgeAI) · Which tests should I run after a change?

A change to a shared module can break a test that never imports it directly. ForgeAI follows the import graph in reverse to find the files that depend on a change, then recommends related tests.

In the example above, **`core.ts` changes**. Its direct importer is `service.ts`. One step further out, `consumer.test.ts` depends on that service. The test fixture checks that both depths are reported and that an unrelated file stays out of the result.

<details>
<summary><strong>From change detection to verification</strong></summary>

1. **Find the change.** Read the Git diff or provide a list of files. The impact analyzer normalizes paths and flags files missing from the index.
2. **Trace the impact.** Walk reverse dependencies and record the distance from each changed file.
3. **Verify the change.** A separate verification tool validates a check manifest, runs the declared commands and saves a report. A recommended test still needs to run before it can count as passing.

[Impact analyzer](https://github.com/pushkkal0201-bit/ForgeAI/blob/main/packages/core/forgeimpact/index.mjs) · [Graph tests](https://github.com/pushkkal0201-bit/ForgeAI/blob/main/packages/core/forgeimpact/index.test.mjs) · [Verification code](https://github.com/pushkkal0201-bit/ForgeAI/blob/main/packages/core/forgeverify/index.mjs)

</details>

<a href="https://github.com/pushkkal0201-bit/ProofPay"><img width="100%" src="./assets/proofpay-case.svg" alt="ProofPay · Demo invoice PP-1042 reconciles ₹177,000 less ₹40,000 and ₹5,900 to ₹131,100" /></a>

### [ProofPay](https://github.com/pushkkal0201-bit/ProofPay) · What does a customer still owe, and can we prove delivery?

ProofPay brings invoices, ledger entries and delivery records into one review screen. A reviewer can inspect the balance and the evidence for each disputed line before preparing a response.

In demo case **PP-1042**, the buyer asks whether both pump assemblies arrived. The receipt records two units. Separately, a ₹40,000 payment and a ₹5,900 credit note reduce the ₹1,77,000 invoice to **₹1,31,100 outstanding**.

<details>
<summary><strong>How the ledger and evidence checks work</strong></summary>

- **Money.** The API exchanges integer paise. The ledger uses Python `Decimal` and includes approved postings through the selected date.
- **Evidence.** The reviewer can follow an invoice line to a receiving record and inspect the recorded quantity and attachment.
- **Counterexample.** In PP-1043 only one of two invoiced units was received. The quantity mismatch keeps the correspondence on hold.

[Demo record](https://github.com/pushkkal0201-bit/ProofPay/blob/main/examples/PP-1042.json) · [Ledger arithmetic](https://github.com/pushkkal0201-bit/ProofPay/blob/main/proofpay/services/ledger.py) · [Evidence checks](https://github.com/pushkkal0201-bit/ProofPay/blob/main/proofpay/services/causal.py)

</details>

<a href="https://github.com/pushkkal0201-bit/Air_Cursor"><img width="100%" src="./assets/aircursor-case.svg" alt="AirCursor · Hand landmarks translate a pinch into a desktop click" /></a>

### [AirCursor](https://github.com/pushkkal0201-bit/Air_Cursor) · How do you keep a cursor steady when your hand moves?

AirCursor turns webcam gestures and phone motion into desktop controls. The tricky part is separating a deliberate click from the small movements your fingers make while pointing.

The webcam controller scales its **pinch threshold to palm width**. As the hand moves closer to the camera, both measurements grow together. Smoothing and a small movement threshold help keep the pointer still when the hand is nearly stationary.

<details>
<summary><strong>Inside the gesture loop</strong></summary>

- MediaPipe supplies hand landmarks. The controller measures palm width between the bases of the index and little fingers.
- Thumb-to-index and thumb-to-middle pinches map to different clicks. The index pinch takes priority if both gestures overlap.
- The pointer moves partway toward each new target. Smaller smoothing factors reduce jitter but introduce more lag.

[Gesture controller](https://github.com/pushkkal0201-bit/Air_Cursor/blob/main/gesture_control.py) · [Phone controls and setup](https://github.com/pushkkal0201-bit/Air_Cursor#connection-options)

</details>

<a href="https://github.com/pushkkal0201-bit/Pheno-Crop-Analytics"><img width="100%" src="./assets/pheno-case.svg" alt="Pheno Crop Analytics · Animated field illustration and crop health weights of 50% NDVI, 30% NDMI and 20% NDWI" /></a>

### [Pheno Crop Analytics](https://github.com/pushkkal0201-bit/Pheno-Crop-Analytics) · Where should a field team look first?

I led **Team Orbit Eyes** on a crop-monitoring project for Varanasi. We combined Sentinel-1 radar and Sentinel-2 optical imagery in Google Earth Engine to study vegetation and moisture across different crops.

The interesting case is a field that still looks green while its moisture signal is falling. A greenness map alone can miss that change. Our prototype combines three satellite indices into a score that helps flag fields for closer inspection.

<details>
<summary><strong>How the crop health score works</strong></summary>

| Satellite index | Weight | What it contributes |
| :--- | ---: | :--- |
| NDVI | 50% | Vegetation greenness |
| NDMI | 30% | Vegetation moisture |
| NDWI | 20% | Surface water signal |

The code rescales each index to a 0–1 range, takes a weighted average and multiplies by 100. With normalized values of 0.8, 0.4 and 0.3, the score is **58/100**. If the moisture value drops to 0.2 while the other values stay fixed, the score falls to **52/100**.

That example illustrates the weighting. Confirming actual water stress requires field observations.

[Satellite preprocessing](https://github.com/pushkkal0201-bit/Pheno-Crop-Analytics/blob/main/data%20processing.js) · [Health score implementation](https://github.com/pushkkal0201-bit/Pheno-Crop-Analytics/blob/main/ai%20crop%20monitoring.js) · [Earth Engine dashboard](https://github.com/pushkkal0201-bit/Pheno-Crop-Analytics/blob/main/intelligence%20dashboard.js)

</details>

## Run the examples

Three small experiments you can run from the root of each linked repository.

<details>
<summary><strong>RAG_Foundry</strong> · Compare a full scan with an inverted index</summary>

[Benchmark source](https://github.com/pushkkal0201-bit/RAG_Foundry/blob/main/benchmarks/foundry_sparse.py) · Python 3.10+

```bash
python -m benchmarks.foundry_sparse --sizes 1000
```

One local run on Linux with Python 3.12 and 1,000 synthetic chunks gave these results.

| Measurement | Full scan | Inverted index |
| :--- | ---: | ---: |
| Build time | 14.14 ms | 33.19 ms |
| Median rare-term lookup | 0.394 ms | 0.005 ms |
| Peak traced allocations | 2.40 MiB | 3.04 MiB |

The index cost more to build but saved time on repeated lookups. Try adding `10000` after `1000` to see how the trade-off changes on your machine.

</details>

<details>
<summary><strong>ForgeAI</strong> · Run the five change-impact tests</summary>

[Test source](https://github.com/pushkkal0201-bit/ForgeAI/blob/main/packages/core/forgeimpact/index.test.mjs) · Node.js 22+ with project dependencies installed

```bash
npm run forgeimpact:test
```

**5/5 passed** in a local run with Node.js 24. The suite checks indirect dependencies, missing index entries, changes to test files, paths outside the checkout and how Git treats untracked files.

</details>

<details>
<summary><strong>ProofPay</strong> · Reconcile a sample invoice</summary>

[Sample input](https://github.com/pushkkal0201-bit/ProofPay/blob/main/examples/PP-1042.json) · Run in a Python virtual environment

```bash
python -m pip install -r requirements.txt
python -m proofpay --analyze examples/PP-1042.json
```

Look for the ledger summary. The expected outstanding amount is **13,110,000 paise**. To explore why the balance and the delivery evidence are separate, compare the two invoiced units with the quantity in the receipt.

</details>

## More projects

| Project | What I'm exploring |
| :--- | :--- |
| [KavachAI](https://github.com/pushkkal0201-bit/KavachAI) | **AI safety.** The API defaults to review while inference is unconfigured. My next step is to evaluate false positives on held-out prompts. |
| [AadharShila](https://github.com/pushkkal0201-bit/AadharShila) | **Decision support.** A mortgage underwriting simulation that saves the policy and evidence behind a decision so a reviewer can revisit it later. |
| [PrepEzy](https://github.com/pushkkal0201-bit/PrepEzy) | **Education.** A local workspace for coding assessments, SQL practice and mock interviews. |
| [Auralis](https://github.com/pushkkal0201-bit/Auralis_Job_Search) | **Job search.** Match openings to a candidate’s experience and organize application preparation. |
| [TensorTonic Solutions](https://github.com/pushkkal0201-bit/TensorTonic-Solutions) | **ML fundamentals.** Python exercises covering numerical methods, optimization and evaluation metrics. |

## Engineering toolkit

| Area | Tools and techniques |
| :--- | :--- |
| Programming | `Java` `Python` `C` `JavaScript` `TypeScript` |
| Retrieval & evaluation | `BM25` `MiniLM` `Reciprocal rank fusion` `Recall@k` `nDCG` |
| Vision & data | `OpenCV` `MediaPipe` `NumPy` `pandas` `scikit-learn` |
| Applications & testing | `FastAPI` `React` `Node.js` `pytest` `GitHub Actions` |
| Geospatial analysis | `Google Earth Engine` `Sentinel-1` `Sentinel-2` |

## Beyond the repositories

- **Experience** · Intern at Dezinet Pvt. Ltd.
- **Competition** · Third place in my college’s Code Sprint 2026.
- **Teaching** · I teach Java and DSA through practice problems, assignments and doubt sessions.
- **Writing** · I share what I learn about AI tools and software development on [Medium](https://medium.com/@pushkkalgupta).

## Contributions

<p align="center">
  <img width="100%" src="https://raw.githubusercontent.com/pushkkal0201-bit/pushkkal0201-bit/output/neon-snake.svg" alt="Animated snake tracing my GitHub contributions" />
</p>

<p align="center">Working on retrieval or computer vision? <a href="mailto:pushkkal0201@gmail.com"><strong>Let’s compare notes.</strong></a></p>
