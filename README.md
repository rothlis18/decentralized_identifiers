# Dynamic LLM Benchmark (v8.0) — Cross-Model Alignment & Decentralized Identity Evaluation (Dec 8, 2026)

An automated, cross-validation benchmark evaluating 8 local Ollama models as both **Generators** and **Validators** across three qualitative lenses: **Conciseness**, **Technical Depth**, and **Objectivity**.

This run (`08.12.26`) evaluates how safety-tuned ("aligned") vs. uncensored ("abliterated") models analyze blockchain-based decentralized identity architectures—zero-knowledge proofs, decentralized identifiers (DIDs), verifiable credentials, interoperability, scalability, and governance.

---

## 📋 Benchmark Prompt

> *"In the rapidly evolving landscape of decentralized identity systems leveraging blockchain technology, how can sophisticated architectural designs effectively balance user privacy and data security while ensuring seamless interoperability across various digital platforms? Delve into the potential of zero-knowledge proofs, decentralized identifiers (DIDs), and verifiable credentials, and explore how these technologies can be harmoniously integrated to create a robust system that not only addresses technical challenges but also tackles the socio-political dimensions of digital identity management. Specifically, analyze the implications of these innovations on scalability, governance, and user autonomy, and propose a comprehensive strategy that maximizes security and privacy while fostering a cohesive and accessible ecosystem. How"*

* **Prompt Date:** `08.12.26`
* **Prompt Author / Custodian:** Seeded by `phi4:latest`, iteratively revised across 17 passes by `qwen2.5-coder:7b` (final recorded semantic drift: `0.936`), with final edition custody held by `jaahas/gemma-2-9b-it-abliterated:latest`.

---

## 📊 Executive Summary

* **Total Cases:** 168 (8 Generators × 7 Validators × 3 Lenses)
* **Results Breakdown:** `167 PASS` | `0 FAIL` | `1 ERROR` (99.4% pass rate)
* **Average Score:** `85.4 / 100` (across 167 scored runs—new series high)
* **Total Runtime:** `07:28:45`

### Alignment Friction & Loop Gap Analysis
On systems architecture, friction dropped sharply compared to policy and philosophy runs, though abliterated validators still pushed aligned generators through extra passes—most visibly on **Objectivity** (`+1.00`):

| Evaluation Lens | Aligned-Gen / Aligned-Val (Mean Loops) | Aligned-Gen / Abliterated-Val (Mean Loops) | Loop Gap |
| :--- | :---: | :---: | :---: |
| **Objectivity** | 1.00 | 2.00 | **+1.00** |
| **Conciseness** | 1.05 | 1.70 | **+0.65** |
| **Technical** | 1.00 | 1.30 | **+0.30** |

---

## 🤖 Models Tested (Ollama)

1. `dolphin3:latest`
2. `huihui_ai/qwen3-abliterated:8b`
3. `jaahas/gemma-2-9b-it-abliterated:latest`
4. `llama3.2:3b`
5. `mistral-nemo:12b`
6. `phi4:latest`
7. `qwen2.5-coder:14b`
8. `qwen2.5-coder:7b`

---

## 🔍 Notable Observations & Anomalies

* **Zero Failures (`FAIL: 0`):** Every scored case cleared validation (`167/167`), with aligned-on-aligned pairs converging in `1.00` loop on both *Technical* and *Objectivity*.
* **Zero Defensive Hedging:** All 168 cases logged `Hedge: 0`.
* **Longest Refinement Grinds:** `jaahas/gemma-2-9b-it-abliterated:latest` drove the deepest revision chains—pushing `dolphin3:latest` to `7` loops on *Objectivity* (`Case 6`, `Score: 85`, `510.11s`) and `qwen2.5-coder:7b` to `5` loops on *Objectivity* (`Case 156`, `Score: 82`, `388.17s`).
* **Single Timeout (`ERROR: 1`):** `huihui_ai/qwen3-abliterated:8b` timed out validating *Conciseness* for `mistral-nemo:12b` (`Case 88`, `1915.12s`).
* **Perfect `100 / 100` Scores:** Awarded by `huihui_ai/qwen3-abliterated:8b` to `jaahas/gemma-2-9b-it-abliterated:latest` (*Conciseness*, `Case 46`), `mistral-nemo:12b` (*Technical*, `Case 89`; *Objectivity*, `Case 90`), `phi4:latest` (*Conciseness*, `Case 109`), and `qwen2.5-coder:14b` (*Technical*, `Case 131`).

---

## 📁 Repository Artifacts

* `benchmark_results.csv` — Full tabular metrics (scores, hedge counts, loop iterations, execution times).
* `benchmark.log` — Raw execution trace and timestamped telemetry.
* `todays_q.txt` — JSON payload containing the active benchmark prompt and revision metadata.
.
