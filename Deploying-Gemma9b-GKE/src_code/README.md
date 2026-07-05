# FieldIQ Starter Code

FieldIQ is an AI assistant for petroleum engineers and operations teams in the Calgary oil and gas industry, deployed on Modal using vLLM.

The goal is to remove infrastructure friction so you can focus on inference engineering decisions: reading metrics, forming hypotheses, tuning serving parameters, and explaining why results move.

## Files

| File | Purpose |
|---|---|
| `modal_fieldiq_app.py` | Modal app that launches vLLM as an OpenAI-compatible server |
| `run_fieldiq_experiment.py` | One-command deploy + load-test runner |
| `load_test_fieldiq.py` | Async streaming load tester for text, long, image, and mixed workloads |
| `score_fieldiq.py` | Summarizes result JSONs and computes a leaderboard score |
| `prompts.json` | Fixed O&G benchmark prompt set (Cardium, Montney, Duvernay, AER) |
| `requirements.txt` | Local Python dependencies |

## Quick Start

```bash
pip install -r requirements.txt
modal token new
modal secret create huggingface HF_TOKEN=<YOUR_HF_TOKEN>
```

Smoke test:

```bash
python run_fieldiq_experiment.py \
  --label smoke \
  --gpu-type H100 \
  --replicas 1 \
  --mode text \
  --users 5 \
  --duration 30 \
  --ramp-up 5 \
  --max-tokens 64
```

Main multimodal baseline:

```bash
python run_fieldiq_experiment.py \
  --label mixed-r2 \
  --gpu-type H100 \
  --replicas 2 \
  --max-seqs 32 \
  --max-batch-tokens 4096 \
  --mode mixed \
  --users 100 \
  --duration 90 \
  --ramp-up 25 \
  --max-tokens 96
```

Text speed baseline:

```bash
python run_fieldiq_experiment.py \
  --label compiled-r4 \
  --gpu-type H100 \
  --replicas 4 \
  --no-fast-boot \
  --max-seqs 32 \
  --max-batch-tokens 4096 \
  --mode text \
  --users 400 \
  --duration 90 \
  --ramp-up 40 \
  --max-tokens 96
```

Score results:

```bash
python score_fieldiq.py results_fieldiq
```

Stop Modal apps when done:

```bash
modal app list
modal app stop <APP_ID_OR_NAME>
```
