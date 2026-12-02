# Merchant Ledger

## Official fight card

# Fight card: Otari Fight Night

**merchant-ledger** beat the stock team by **+11.1 points**: net repair 29.6% vs 18.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T08:13:01+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: macOS 27.2.1 (arm64)
- CPU: Apple M4
- RAM: 16 GB
- GPU: Apple M4 (unified memory)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 18.5% | **29.6%** (+11.1) |
| Problems fixed | 40 / 81 | 32 / 81 |
| Clean cells broken | 25 | 8 |
| Cells exactly right (reference) | 75.1% | 72.2% |
| Duplicates kept | 0 | 5 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 1 |
| Rows a model lost or garbled (kept as-is) | 10 | 12 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 42 | 0 |
| Request seconds (including failures) | 180.3 | 123.7 |
| Requests | 12 | 15 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 9.6 | 15.3 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 17.6%, amount 84.6%, category 42.9%, note 33.3%

Repair rate per column, yours: date 60.0%, vendor 5.9%, amount 38.5%, category 39.3%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 15 |
| Errors | 0 | 0 |
| Prompt tokens | 17577 | 18889 |
| Completion tokens | 6483 | 2745 |
| Avg gateway latency (ms) | 15008 | 8151 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| normalize | qwen2.5:3b | 15 | 58 | 123.7 | 12 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| normalize | 18889 | 2745 | 100.0% | 100.0% | ollama: 15 |

Most request time: **normalize** (100.0%). Most tokens: **normalize** (100.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://192.168.5.2:11434`
- Prompt bytes: stock 1746, yours 1568
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `1a6c36535ce4`, stock `13571dac3037`.

## Team design and results

Merchant Ledger gives four transactions at a time to one local Qwen 2.5 3B model. A single normalization pass keeps each transaction’s date, amount, vendor, category and note together. There is no second pass that can rewrite a correct cell.

The first version broke 43 clean cells on seed 12345 and finished at 0.0% net repair. In the same stage, I added the starter kit’s example rows, distinguished title-case shop names from lowercase categories, and made preservation of nonempty notes explicit. On the same input the revised team broke 8 clean cells and fixed 32 of 81 problems. Stock fixed 40 but broke 25. The revised team won on net repair while leaving five duplicates in the file.

On a second seed (271828), the same team left every clean cell intact and fixed 42 of 93 problems. Stock fixed 57 and broke 7, so it won 53.8% to 45.2%. Across both seeds the single pass caused fewer regressions, but on the second it missed too many repairs to win. Both cards passed the official integrity check.

## Otari feedback

**Where did setup slow down?** On this M4 Mac the Docker and Ollama commands pointed to apps that had already been removed. Checking that both commands could reach their daemons would have caught that before the first run. The first run also had to fetch the VM image, the gateway and 1.93 GB of model weights.

**What information was hard to find?** I wanted the gateway version alongside its health status. A request to `/api/v1/health` returned only `{"status":"healthy"}`. The referee found Otari 0.54.0 in the Compose startup logs. Returning the version in the health response would make setup easier to verify.

**Would you use it for your own local models?** I’d use it when comparing models because I want a per-team usage record.

## Demo

Entrant recording pending.
