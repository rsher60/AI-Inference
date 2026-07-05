# FieldIQ — Change Log

This file documents every change made when adapting the InferTutor Arena capstone
project into **FieldIQ**, an AI assistant for petroleum engineers in the Calgary
oil and gas industry.

The approach taken is **Path A (surface rebrand + domain prompts)**: the inference
infrastructure is untouched. Only the identity layer (app name, system prompt,
benchmark questions) and file names were changed. The deployment, scoring formula,
load tester, and experiment runner all work exactly as before.

---

## 1. File Renames

All files were renamed from the `infertutor` namespace to `fieldiq` to make the
project self-contained and presentable as an O&G portfolio piece.

| Old name | New name |
|---|---|
| `modal_infertutor_app.py` | `modal_fieldiq_app.py` |
| `run_infertutor_experiment.py` | `run_fieldiq_experiment.py` |
| `load_test_infertutor.py` | `load_test_fieldiq.py` |
| `score_infertutor.py` | `score_fieldiq.py` |

**Why:** Any Calgary O&G engineer or hiring manager looking at this repository
should immediately see a product that belongs in their industry, not a university
workshop artifact.

---

## 2. `prompts.json` — Full Replacement

This is the most substantive change. The entire prompt set was replaced with
petroleum engineering content specific to the Western Canadian Sedimentary Basin (WCSB).

### System Prompt

**Before:**
```
"You are InferTutor, a precise AI tutor for an inference engineering workshop.
Answer with concrete systems reasoning. Keep answers compact, technical, and
useful for a student optimizing vLLM serving."
```

**After:**
```
"You are FieldIQ, a precise AI assistant for petroleum engineers and operations
teams in the Calgary oil and gas industry. Answer with concrete engineering
reasoning. Keep answers technical, accurate, and practical for engineers working
on drilling, reservoir, production, and regulatory challenges in the Western
Canadian Sedimentary Basin (WCSB)."
```

**Why:** The system prompt is the only "knowledge injection" in this architecture
(there is no RAG, no vector database). It sets the persona and constrains the
model's tone, domain focus, and terminology. Changing it is enough to turn the
model into a credible O&G assistant for demo purposes.

---

### Text Prompts (10 short technical questions)

These replace the 10 vLLM/inference questions with O&G equivalents. Each tests
the same thing as before — short-context decode throughput and streaming latency
— but with domain-appropriate content.

| # | Old (inference engineering) | New (petroleum engineering) |
|---|---|---|
| 1 | TTFT spike diagnosis at 200 users | Montney horizontal well declining wellhead pressure diagnosis |
| 2 | Why decode is memory-bandwidth bound | Why horizontal wells outperform vertical in tight oil (Duvernay/Montney) |
| 3 | Replicas vs tensor parallelism for 4B model | Difference between OOIP and recoverable reserves in Cardium pools |
| 4 | What to tune first: max_num_seqs vs max_num_batched_tokens | Pump jack diagnostic checklist (torque increase + fluid level drop) |
| 5 | Prefix caching with shared system prompt | How waterflooding works and when it loses efficiency in Cardium pools |
| 6 | max_num_batched_tokens tradeoff: throughput vs ITL | Darcy's Law variables and permeability impact in Duvernay vs Cardium |
| 7 | Why 8 GPU run has more errors than 4 GPU | ESP vs gas lift selection for a 2,000m TVD horizontal Montney well |
| 8 | Chunked prefill protecting decode latency | Lost circulation remediation at 1,800m in the Banff formation |
| 9 | Low GPU utilization and low RPS diagnosis | Solution gas drive vs edge water drive — which is more common in WCSB |
| 10 | Tensor parallelism vs replication for Qwen 4B | Why AER requires pressure buildup tests during well suspension |

---

### Long Prompts (2 large-context questions)

These replace the generic inference workshop context with realistic O&G engineering
scenarios. They exist to stress-test chunked prefill and KV cache behaviour under
large prefills — the inference engineering challenge is identical, but the content
is now domain-authentic.

**Before (both prompts):** Repeated vLLM course notes (KV cache, GQA, FlashAttention,
PagedAttention...) followed by an inference debugging question.

**After:**

- **Long prompt 1 — Pembina Cardium waterflood design:**
  A detailed well context for the Pembina Cardium pool (1,600m TVD, 14 MPa initial
  pressure, 8.2 MPa current, 12% OOIP primary recovery, rising GOR indicating
  solution gas depletion) repeated to create a long prefill, followed by a request
  to design a waterflood injection plan with pattern type, injection pressure, rate,
  and KPIs.

- **Long prompt 2 — Montney completion plan review:**
  A hydraulic fracturing completion plan for a Montney horizontal well (3,000m
  lateral, 2,800m TVD, 40 frac stages, plug-and-perf, 2.2 t proppant/stage,
  slickwater at 14 m³/min) repeated for prefill length, followed by a risk review
  question referencing AER Directive 083.

**Why these specific scenarios:** Pembina Cardium and Montney are the two most
recognizable Alberta reservoirs for any Calgary O&G audience. Using them makes the
demo immediately credible. The long-prompt repetition pattern is preserved from the
original because it is what actually stresses the serving system.

---

### Image Prompts (4 visual interpretation questions)

These replace generic inference diagram questions with O&G visual interpretation
questions. The load tester sends a small synthetic PNG for all image prompts (this
is unchanged infrastructure) — the questions are what changed.

| # | Old | New |
|---|---|---|
| 1 | "What bottleneck for high TTFT in this serving diagram?" | Well log interpretation: sand vs shale from log signatures |
| 2 | "Is this workload prefill-heavy or decode-heavy?" | Production decline curve: exponential vs hyperbolic decline type |
| 3 | "Two vLLM knobs to try from this load test dashboard" | Process flow diagram: operational bottleneck + control valve placement |
| 4 | "Replicas or tensor parallelism from this architecture sketch?" | Pressure-time well test chart: buildup vs drawdown, reservoir pressure inflection |

**Why:** Well logs, decline curves, P&IDs, and well test charts are exactly the
kinds of images a real petroleum engineer would upload to an AI assistant. This
makes the multimodal workload track credible for an O&G audience, while still
exercising the vision encoder path in vLLM exactly as the original did.

---

## 3. `modal_fieldiq_app.py` — Docstring and App Name

**Changes:**
- Module docstring updated to describe FieldIQ and its O&G context.
- `modal.App("infertutor-arena")` → `modal.App("fieldiq-arena")`

**Why the app name matters:** Modal uses this name to identify the deployed
endpoint. All experiments will now appear in the Modal dashboard under `fieldiq-*`
labels (e.g., `fieldiq-smoke`, `fieldiq-mixed-r2`), making it unambiguous that
this is your project.

**What was NOT changed:** Every serving parameter (`max_num_seqs`,
`max_num_batched_tokens`, `max_model_len`, prefix caching, chunked prefill, GPU
configuration, etc.) is identical. The inference engineering levers are untouched.

---

## 4. `run_fieldiq_experiment.py` — Cross-References and Labels

**Changes:**
- `TEMPLATE = ROOT / "modal_infertutor_app.py"` → `ROOT / "modal_fieldiq_app.py"`
- `GENERATED = ROOT / "modal_infertutor_app_generated.py"` → `ROOT / "modal_fieldiq_app_generated.py"`
- Load test subprocess call: `load_test_infertutor.py` → `load_test_fieldiq.py`
- App name prefix: `f"infertutor-{args.label}"` → `f"fieldiq-{args.label}"`
- App replacement string updated to match new `modal.App("fieldiq-arena")` value
- `argparse` description: "Deploy and benchmark InferTutor" → "Deploy and benchmark FieldIQ"
- Rich panel title: "InferTutor Experiment" → "FieldIQ Experiment"

**Why:** This file orchestrates the entire experiment pipeline by patching the
Modal app file with config values and then calling the load tester. Every file
path reference had to be updated so the pipeline resolves correctly after the
file renames. The app name prefix change ensures Modal dashboard labels stay
consistent with the new branding.

---

## 5. `load_test_fieldiq.py` — Display Labels and Results Directory

**Changes:**
- Live table title: `"InferTutor Load Test - {elapsed}s"` → `"FieldIQ Load Test - {elapsed}s"`
- Results output directory: `ROOT / "results_infertutor"` → `ROOT / "results_fieldiq"`
- Module docstring updated.

**Why the results directory matters:** The scorer (`score_fieldiq.py`) defaults
to reading from `results_fieldiq`. If the load tester wrote to `results_infertutor`,
running `python score_fieldiq.py` without arguments would find nothing. Both files
must agree on the directory name.

---

## 6. `score_fieldiq.py` — Leaderboard Title and Default Path

**Changes:**
- Default results path: `"results_infertutor"` → `"results_fieldiq"`
- Leaderboard table title: `"InferTutor Leaderboard"` → `"FieldIQ Leaderboard"`
- Module docstring updated.

**Why:** The scoring formula itself (`goodput * users / (ttft * itl * gpus)`) is
unchanged — it is domain-agnostic and penalises latency and wasted GPUs regardless
of what the model is answering. Only the labels around it changed.

---

## 7. `README.md` — Full Rewrite

The README was rewritten to:
- Introduce FieldIQ as an O&G AI assistant for Calgary engineers.
- Update the file table to reflect all new file names.
- Update all three example commands (`--label smoke`, `mixed-r2`, `compiled-r4`)
  to call `run_fieldiq_experiment.py` and `score_fieldiq.py`.

---

## What Was NOT Changed

The following are deliberately unchanged and explain why this is still a valid
inference engineering project:

| Unchanged | Reason |
|---|---|
| Model (`Qwen/Qwen3-VL-4B-Instruct`) | Multimodal capability is real and necessary — well logs and P&ID diagrams are visual |
| Scoring formula | Domain-agnostic; rewards low latency and GPU efficiency regardless of domain |
| Load tester logic | Async user simulation, TTFT/ITL measurement, streaming — all identical |
| vLLM serving parameters | The optimization levers (replicas, caching, chunked prefill, batch knobs) are the same |
| Modal infrastructure | Container config, GPU allocation, health checks — all unchanged |
| Workload modes | `text`, `long`, `image`, `mixed` — same four modes, same traffic blend ratios |
| `requirements.txt` | No new dependencies introduced |

---

## What Path B Would Add (not done yet)

Path A (this change set) uses only the model's pre-trained knowledge of petroleum
engineering. To ground answers in *actual* company documents, the next step would
be:

- Add a vector database (e.g., Qdrant, Weaviate, or pgvector).
- Embed AER directives, well completion reports, or formation evaluation manuals.
- Add a retrieval step before each vLLM call to inject relevant context.
- This is a meaningful architectural addition on top of what exists here.
