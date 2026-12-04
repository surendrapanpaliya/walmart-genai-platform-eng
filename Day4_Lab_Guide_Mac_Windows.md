# Day 4 — Operate & Improve: Step-by-Step Lab Guide (Mac + Windows edition)

GenAI Platform Engineering · Monitoring, alerts, drift, distributed training, A/B tests, retraining and governance — on a Mac (M1–M4) or a Windows PC with PowerShell. **No Linux machine and no NVIDIA GPU needed.**

![Lab 4.1 on your own computer: every process runs natively, Prometheus collects, Alertmanager routes, Grafana shows](images/d4os_native.png)

| Item | Details |
|---|---|
| Instructor | Surendra Panpaliya — Founder & Lead Trainer, GKTCS Innovations |
| Session | Day 4 of 4 · 4 hours online · about 200 participants · about 75% demo / 25% hands-on |
| Your computer | Mac M1/M2/M3/M4 (Terminal, zsh) **or** Windows 10/11 (PowerShell). Admin rights to install tools. |
| Not needed | Linux, an NVIDIA GPU, CUDA, a cloud account. Docker Desktop is optional. |
| Repository | https://github.com/surendrapanpaliya/walmart-genai-platform-eng |
| Running case | Retail catalog assistant: “Water Bottle, 750 mL” → Water bottle; “Adventure Kit” → NEEDS_REVIEW. All data is synthetic. |

> **Security rule.** GitHub access for the lab and content is provided by the instructor, Surendra Panpaliya. Never paste passwords, tokens, one-time codes, Grafana passwords or VM credentials in chat, screenshots or files you commit. Installers and Grafana ask for passwords in their own window — type them there.

# 1. How to use this guide

Every step has the same shape, so you always know what to do next:

| Part of a step | What you do |
|---|---|
| **Goal** | One sentence: what you will have at the end of the step. |
| **MAC · Terminal (zsh)** block | Copy each line and press Enter. One command per line — nothing to edit unless the step says so. |
| **WINDOWS · PowerShell** block | The same step for Windows. Never mix the two blocks. |
| **Part → What it means** | A small table that explains every new word in the command. |
| **Expected output** | What you should see. “(tested)” = copied from a real run. “(shape)” = numbers will differ on your machine. |
| **Verify 🔎** | A check that proves the step worked before you move on. Do not skip it. |
| **Checkpoint ✅** | The short statement you should be able to say out loud. |
| **If it fails** | The most common error and its one-line fix. More in section 8. |

## 1.1 Rules that prevent 90% of problems

1. Run every command from the **repository folder** `walmart-genai-platform-eng` unless the step says `cd`. Lab 4.2 is the one exception: it runs inside `day4/lab4_2_experiments`.
2. Activate the lab Python first. Mac: `source .venv/bin/activate`. Windows: `.\.venv\Scripts\Activate.ps1`. Your prompt then starts with `(.venv)`.
3. On a Mac with Anaconda, run `conda deactivate` first if the prompt shows `(base)`.
4. Background processes are started and stopped **only with `labctl.py`** — no `&`, `nohup`, `pkill` or extra windows needed.
5. When something looks wrong, run `python day4/labctl.py status` and `python day4/labctl.py logs <name>` before anything else.
6. Windows paths use `\`, Mac paths use `/`. PowerShell uses `$env:NAME = "value"` and `Invoke-RestMethod`; zsh uses `export` and `curl`.

## 1.2 Three terminals

You need at most two terminal windows. Labctl runs the background processes, so the windows stay free:

| Window | Used for |
|---|---|
| T1 (main) | All commands in this guide. |
| T2 (optional) | Day 2 llama-server for real LLM metrics (Step 4.1-8), or watching logs. |
| Browser | Prometheus http://localhost:9090 · Grafana http://localhost:3000 · Alertmanager http://localhost:9093 |

# 2. Words you will use today

| Term | Plain meaning | Example from today |
|---|---|---|
| Metric | A number measured again and again over time | `catalog_requests_total` = how many requests so far |
| Prometheus | Open-source database that **scrapes** (pulls) metrics every few seconds and evaluates alert rules | Reads http://localhost:8080/metrics every 5 s |
| Exporter | A small program that turns something into Prometheus metrics | `hw_exporter.py` turns GPU/CPU/RAM into metrics |
| PromQL | Prometheus query language | `histogram_quantile(0.95, …)` = p95 latency |
| Grafana | Dashboards on top of Prometheus | Panel “Latency p50/p95/p99” |
| Alert rule | A PromQL condition that must stay true for a time (`for:`) | `max(catalog_drift_psi) > 0.2` for 1 minute |
| Alertmanager | Groups alerts and sends them to people/tools | Sends to our receiver on :9095 (stand-in for Slack/PagerDuty) |
| p95 latency | 95% of requests are faster than this | p95 = 50 ms normally, 1000 ms in the drill |
| TTFT | Time to first token — how long until the first word appears | Panel “TTFT p95” |
| SLO / error budget | Target (99.9% success) and the failures you may “spend” | 0.1% of requests per month may fail |
| Burn rate | How fast the error budget is used; 14.4× = 2% of the month in 1 hour | Alert ErrorBudgetFastBurn |
| Drift | Live data no longer looks like the data the model was built for | New season: yoga gear, fitness rings |
| PSI | Population Stability Index: <0.1 stable, 0.1–0.2 moderate, >0.2 drift | PSI 1.07 after the drift scenario |
| Online accuracy | Accuracy measured from human-reviewed answers in production | Falls from 1.00 to about 0.6 under drift |
| Ray Train | Library that splits training across workers (data-parallel) | 2 workers, each trains on half the data |
| DDP | Distributed data parallel: each worker computes gradients, they are averaged | `--no-ray` shows the same averaging in one process |
| Champion / challenger | Current production model / new candidate | v1 / v3, then v4 |
| A/B test | Split users between champion and challenger and compare | 50/50 split through the proxy on :8090 |
| Bandit | A/B test that moves traffic to the winner while it learns | Thompson sampling sends 98% to v3 |
| Model registry | Versioned list of models with evidence and aliases | `production`, `challenger` aliases |
| labctl | Our one tool to start/stop/check lab processes on Mac and Windows | `python day4/labctl.py status` |

![The open-source observability stack used today](images/observability_stack.png)

# 3. Day 4 at a glance

| Start | Min | Segment |
|---|---|---|
| 0:00 | 15 | Welcome, Day 3 recap, poll, running case |
| 0:15 | 40 | Module 4.1 — monitoring, logging, drift, alerting (Demo A on the instructor’s Mac) |
| 0:55 | 35 | Distributed scale — Ray, Spark, HA, bursty autoscaling (Demo B) |
| 1:30 | 30 | Lab 4.1 (hands-on) |
| 2:00 | 10 | Break |
| 2:10 | 35 | Module 4.2 — A/B tests, bandits, retraining, lifecycle (Demo C) |
| 2:45 | 20 | Governance — approvals, SLAs, incidents, checklist |
| 3:05 | 30 | Lab 4.2 (hands-on) |
| 3:35 | 25 | Troubleshooting, quiz, takeaways, 4-day recap, Q&A |

## 3.1 What runs where (no Linux, no NVIDIA)

| Need | Mac M1–M4 | Windows + PowerShell | If it does not work |
|---|---|---|---|
| Prometheus + Alertmanager | Homebrew (installed by `setup_monitoring.py`) | Zip in `day4\tools` (installed by `setup_monitoring.py`) | `watch_metrics.py` + `alert_check.py` |
| Grafana | Homebrew service | winget service | Prometheus Graph page |
| GPU metrics | Apple GPU via `hw_exporter.py` (ioreg) | Any GPU via `hw_exporter.py` (Windows counters) | CPU/RAM only (VMs) |
| Real LLM metrics | Day 2 llama-server on Metal | Day 2 llama-server (Vulkan/CPU) | Catalog app metrics |
| Ray Train | CPU (Ray) | CPU (Ray) | `--no-ray` (Mac: `--device mps`) |
| Spark | Java 17 + pyspark | Java 17 + pyspark (`--local-write`) | `preprocess_pandas.py` |
| Kubernetes demo | Docker Desktop / kind (Day 3), CPU | Docker Desktop / kind, CPU | Slides |

NVIDIA DCGM, `--gpus all`, GPU node pools and vLLM GPU deployments appear in the slides as **production references**. Today you measure the same ideas — GPU busy %, memory, tokens per second, queue length — with tools that work on your laptop.

## 3.2 Ports used today

| Port | Process | Started by |
|---|---|---|
| 8000 | Day 2 llama-server (optional, real LLM) | Day 2 start script |
| 8080 | catalog app | `labctl start app` |
| 8081 / 8082 | champion / challenger (Lab 4.2) | `labctl start variants` |
| 8090 | A/B proxy (Lab 4.2) | `labctl start proxy` |
| 8300 | Ray Serve demo | `serve_app.py` |
| 9090 / 9093 | Prometheus / Alertmanager | `labctl start monitoring` |
| 9095 | alert receiver | `labctl start receiver` |
| 9101 / 9102 / 9103 | drift monitor / traffic + quality / hw exporter | `labctl start drift\|traffic\|hw` |
| 3000 | Grafana | OS service (brew / winget) |

![labctl: one command for every background process](images/d4os_labctl.png)

# 4. Lab 0 — Set up your computer (do this before the session)

Lab 0 takes 20–30 minutes the first time (mostly downloads). Every step ends with a **Verify** — only continue when it passes.

## Step 0.1 — Get the Day 4 code

**Goal:** your copy of the repository has the `day4` folder with `labctl.py`.

**MAC · Terminal (zsh)**

```zsh
cd ~/walmart/walmart-genai-platform-eng
git pull
ls day4
```

**WINDOWS · PowerShell**

```powershell
cd $HOME\walmart\walmart-genai-platform-eng
git pull
dir day4
```

| Part | What it means |
|---|---|
| `git pull` | Downloads the newest files from GitHub into your copy |
| `ls day4 / dir day4` | Lists the Day 4 folder |

*Expected output (tested)*

```text
README.md  app  common  lab4_1_monitoring  lab4_2_experiments
labctl.py  setup  stop_all.ps1  stop_all.sh
```

> **Verify 🔎** You see `labctl.py` in the list. No repository yet? `git clone https://github.com/surendrapanpaliya/walmart-genai-platform-eng.git` into `~/walmart` (Mac) or `$HOME\walmart` (Windows). GitHub access is provided by the instructor.

## Step 0.2 — Activate the lab Python

**Goal:** the prompt starts with `(.venv)` and Python is 3.10–3.12.

**MAC · Terminal (zsh)**

```zsh
conda deactivate
source .venv/bin/activate
python --version
```

**WINDOWS · PowerShell**

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python --version
```

| Part | What it means |
|---|---|
| `conda deactivate` | Mac with Anaconda only: leaves conda’s (base) so it cannot hide the lab packages. “not found” is fine. |
| `Set-ExecutionPolicy -Scope Process …` | Windows: allows the activate script in THIS window only (no system change) |
| `source .venv/bin/activate / Activate.ps1` | Switches python and pip to the lab’s own packages |

*Expected output (shape)*

```text
(.venv) …walmart-genai-platform-eng %
Python 3.11.9
```

> **Verify 🔎** Prompt shows `(.venv)` and the version is 3.10, 3.11 or 3.12. No .venv folder? Create it — Mac: `python3.12 -m venv .venv` · Windows: `py -3.12 -m venv .venv` — then activate.

## Step 0.3 — Install the core packages

**MAC · Terminal (zsh)**

```zsh
pip install -r day4/setup/requirements-day4.txt
python -c "import fastapi, prometheus_client, psutil, pandas; print('core ok')"
```

**WINDOWS · PowerShell**

```powershell
pip install -r day4\setup\requirements-day4.txt
python -c "import fastapi, prometheus_client, psutil, pandas; print('core ok')"
```

*Expected output (tested)*

```text
core ok
```

> **Verify 🔎** You see `core ok`. A `ModuleNotFoundError` means pip installed into another Python: repeat Step 0.2, then this step.

## Step 0.4 — Install Ray and PyTorch (for distributed training)

**MAC · Terminal (zsh)**

```zsh
pip install -r day4/setup/requirements-day4-ray.txt
python -c "import ray, torch; print('ray', ray.__version__, 'torch', torch.__version__)"
python -c "import torch; print('Apple GPU (mps):', torch.backends.mps.is_available())"
```

**WINDOWS · PowerShell**

```powershell
pip install -r day4\setup\requirements-day4-ray.txt
python -c "import ray, torch; print('ray', ray.__version__, 'torch', torch.__version__)"
```

*Expected output (shape)*

```text
ray 2.60.1 torch 2.x.x
Apple GPU (mps): True        # Mac only
```

> **Verify 🔎** Both versions print. If Ray will not install (rare), continue: Step 4.1-1 has a `--no-ray` fallback that needs only PyTorch.

## Step 0.5 — Install Prometheus, Alertmanager and Grafana (admin, once)

**Goal:** the three monitoring tools are installed natively — no Docker needed.

> **Concept — what gets installed.** Mac uses Homebrew: `brew install prometheus alertmanager grafana`, then starts Grafana as a background service. Windows downloads the official Prometheus and Alertmanager zip files into `day4\tools` and installs Grafana OSS with winget (it runs as a Windows service on port 3000).

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/setup_monitoring.py install
```

Windows: open **PowerShell as Administrator** (Start → type PowerShell → right-click → Run as administrator), then:

**WINDOWS · PowerShell (Administrator)**

```powershell
cd $HOME\walmart\walmart-genai-platform-eng
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python day4\lab4_1_monitoring\monitoring\setup_monitoring.py install
```

Close the Administrator window when it finishes; continue in your normal PowerShell. Check what is installed:

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/setup_monitoring.py versions
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\monitoring\setup_monitoring.py versions
```

*Expected output (shape — versions will differ)*

```text
== Installed
  prometheus    prometheus, version 3.13.5 (branch: HEAD, revision: …)
  alertmanager  alertmanager, version 0.32.0 (branch: HEAD, revision: …)
  promtool      promtool, version 3.13.5 …
  grafana       13.x.x on http://localhost:3000 (database ok)
```

> **Verify 🔎** prometheus, alertmanager and grafana all show a version. Homebrew may install a newer version than the pinned one — that is fine.

> **Tip.** Mac without Homebrew? Install it from https://brew.sh first. Windows download blocked by a proxy? Download `prometheus-3.13.5.windows-amd64.zip` and `alertmanager-0.32.0.windows-amd64.zip` from https://prometheus.io/download/ in a browser, unzip both into `day4\tools`, and run `versions` again.

## Step 0.6 — Connect Grafana to Prometheus and import the dashboard

1. Open http://localhost:3000 in your browser.
2. A brand-new Grafana logs in with user **admin**, password **admin** and asks you to set a new password. Choose one and keep it private.
3. Back in the terminal, run the command below. It asks for that password (typing is hidden) and never saves it.

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/setup_monitoring.py grafana
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\monitoring\setup_monitoring.py grafana
```

*Expected output (shape)*

```text
Grafana password for 'admin' (new install: admin):
data source Prometheus -> http://localhost:9090: HTTP 200 Datasource added
dashboard import: HTTP 200 success
Open: http://localhost:3000/d/catalog-llm-day4/catalog-llm-day-4-mac-windows
```

> **Verify 🔎** The last line prints a dashboard URL. Panels show “No data” until Lab 4.1 starts traffic — that is expected now.

> **Grafana not answering?** Mac: `brew services start grafana`. Windows (Administrator PowerShell): `Start-Service Grafana`. Then repeat this step.

## Step 0.7 — Optional: Java 17 and PySpark (Spark demo only)

**MAC · Terminal (zsh)**

```zsh
brew install openjdk@17
export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"
java -version
pip install -r day4/setup/requirements-day4-spark.txt
```

**WINDOWS · PowerShell (Administrator)**

```powershell
winget install --id EclipseAdoptium.Temurin.17.JDK -e
```

**WINDOWS · PowerShell**

```powershell
java -version
pip install -r day4\setup\requirements-day4-spark.txt
```

Windows: run the second block in a **new** normal PowerShell window (so it sees Java), with `.venv` activated.

> **Verify 🔎** `java -version` prints 17 (or newer). No Java? Skip — the pandas version of the pipeline (Step 4.1-9) needs no Java.

## Step 0.8 — Readiness check

**MAC · Terminal (zsh)**

```zsh
python day4/setup/check_env_day4.py
```

**WINDOWS · PowerShell**

```powershell
python day4\setup\check_env_day4.py
```

*Expected output (shape — trimmed)*

```text
=== Day 4 environment check on … — Darwin 25.x arm64 ===
PASS  Python                     3.11.9
PASS  virtual environment        …/.venv
PASS  py: fastapi                0.115.6
PASS  py: ray                    2.60.1
PASS  py: torch                  2.x  Apple GPU (mps) available
PASS  prometheus                 /opt/homebrew/bin/prometheus
PASS  grafana                    answering on http://localhost:3000
PASS  Apple GPU (ioreg)          readable
PASS  port 8080 (app)            free
Result: READY (WARN items are optional or have a fallback)
```

> **Verify 🔎** The last line says **READY**. Fix every FAIL using the hint on its line, then run the check again. WARN lines are optional.

## Step 0.9 — Optional: start your Day 2 LLM for real GPU and token metrics

Use window **T2**. This is the same command as Day 2; `--metrics` is already switched on in the script.

**MAC · Terminal (zsh)**

```zsh
bash day2/lab2_1_serving/start_llama_server.sh 1
```

**WINDOWS · PowerShell**

```powershell
powershell -ExecutionPolicy Bypass -File day2\lab2_1_serving\start_llama_server.ps1 -Option 1 -Gpu
```

> **Verify 🔎** In T1 run `python day4/labctl.py status` (Windows: `python day4\labctl.py status`). The last line shows `llama-server :8000 up`.

> **Checkpoint ✅** Lab 0 done: `.venv` active, core + Ray installed, Prometheus/Alertmanager/Grafana installed, dashboard imported, readiness check READY.

# 5. Lab 4.1 — Distributed training and a monitoring dashboard

**What you build:** a Ray Train job, then a monitored catalog service with a dashboard, a drift monitor and alerts that reach a receiver — all on your own computer.

![Lab 4.1 pieces: processes on your computer → Prometheus → Alertmanager → receiver; Grafana reads Prometheus. Fallback: watch_metrics.py + alert_check.py](images/d4os_native.png)

> **Tip.** Start of Lab 4.1: `cd` to the repository folder and activate `.venv` (Step 0.2). All Lab 4.1 commands run from the repository folder.

## Step 1 — Distributed training with Ray Train

**Goal:** train a small catalog classifier with 2 Ray workers on CPU and see a checkpoint saved.

> **Concept — data-parallel training.** The data is split into shards; each worker trains on its own shard; after every batch the gradients are averaged (DDP) so all workers keep the same model. On a GPU cluster each worker would own a GPU — the code is the same, only `ScalingConfig(use_gpu=True)` changes.

![Ray Train: shards → workers → averaged gradients → checkpoint](images/ray_train_ddp.png)

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/ray_train/finetune_ray.py --workers 2 --epochs 2 --samples 2000
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\ray_train\finetune_ray.py --workers 2 --epochs 2 --samples 2000
```

| Part | What it means |
|---|---|
| `--workers 2` | Two Ray training workers (processes) — each gets half of the data |
| `--epochs 2` | Two passes over the data |
| `--samples 2000` | Synthetic product titles: half normal, half new-season (drift) |
| `--cpus-per-worker 0.5 (default)` | Lets 2 workers fit on a small laptop |

*Expected output (tested on the build machine; time varies)*

```text
Started a local Ray instance.
Ray Train: mode=tiny workers=2 gpu=False samples=2000 (each worker gets ~1000)
finished in 33s
  epoch 1: train_loss=0.724 val_accuracy=1.000 samples/s/worker=97
  epoch 2: train_loss=0.008 val_accuracy=1.000 samples/s/worker=123
checkpoint: …/ray_train/ray_results/catalog-tiny/checkpoint_…
```

> **Verify 🔎** A `checkpoint:` line is printed. Mac: `ls day4/lab4_1_monitoring/ray_train/ray_results` · Windows: `dir day4\lab4_1_monitoring\ray_train\ray_results` shows `catalog-tiny`.

### If Ray does not install or start — the same idea without Ray

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/ray_train/finetune_ray.py --no-ray --workers 2 --epochs 3 --samples 3000
python day4/lab4_1_monitoring/ray_train/finetune_ray.py --no-ray --device mps --epochs 3
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\ray_train\finetune_ray.py --no-ray --workers 2 --epochs 3 --samples 3000
```

*Expected output (tested, --no-ray on CPU)*

```text
Local data-parallel (no Ray): workers=2 device=cpu samples=3000 (each worker gets ~1500)
  epoch 1: train_loss=0.491 val_accuracy=1.000 samples/s/worker=813
  epoch 2: train_loss=0.001 val_accuracy=1.000 samples/s/worker=25809
finished in 2s
```

`--device mps` (Mac only) trains on the Apple GPU through PyTorch. Ray adds process start-up and scheduling cost, which is why the tiny job is faster without it — Ray pays off when data or models no longer fit one machine.

> **Checkpoint ✅** I can explain what a Ray worker, a shard and gradient averaging are, and I have a checkpoint.

**Poll 4.1-A** Your Ray job runs 2 workers on 2,000 samples. How many samples does each worker train on per epoch?

- A. 2,000
- B. About 1,000
- C. 500
- D. It depends on the GPU

## Step 2 — Start the service, the alert receiver, the hardware exporter and normal traffic

**Goal:** four background processes run and the service is answering about 25 requests per second.

**MAC · Terminal (zsh)**

```zsh
python day4/labctl.py start app
python day4/labctl.py start receiver
python day4/labctl.py start hw
python day4/labctl.py start traffic --scenario normal --rps 25 --duration 900
```

**WINDOWS · PowerShell**

```powershell
python day4\labctl.py start app
python day4\labctl.py start receiver
python day4\labctl.py start hw
python day4\labctl.py start traffic --scenario normal --rps 25 --duration 900
```

| Part | What it means |
|---|---|
| `start app` | Catalog service on :8080 — exposes /metrics, writes JSON logs to day4/logs/app.log |
| `start receiver` | Webhook on :9095 that prints alerts (stands in for Slack/PagerDuty) |
| `start hw` | Exporter on :9103: CPU, RAM and GPU of this computer |
| `start traffic …` | Synthetic shoppers: 25 requests/s for 15 minutes; also plays a human reviewer and exports online accuracy on :9102 |

*Expected output (tested)*

```text
OK    app          http://localhost:8080  pid 1671  MODEL_VERSION=v1
OK    receiver     http://localhost:9095  pid 1678
OK    hw           http://localhost:9103  pid 1680
OK    traffic      http://localhost:9102  pid 1686
```

Look inside the service’s metrics:

**MAC · Terminal (zsh)**

```zsh
curl -s localhost:8080/metrics | grep -E '^catalog_(requests_total|tokens_total)'
python day4/lab4_1_monitoring/monitoring/hw_exporter.py --once
```

**WINDOWS · PowerShell**

```powershell
(Invoke-WebRequest -UseBasicParsing http://localhost:8080/metrics).Content -split "`n" | Select-String '^catalog_(requests_total|tokens_total)'
python day4\lab4_1_monitoring\monitoring\hw_exporter.py --once
```

*Expected output (shape)*

```text
catalog_requests_total{model_version="v1",status="ok"} 1834.0
catalog_tokens_total{kind="prompt",model_version="v1"} 9120.0
catalog_tokens_total{kind="completion",model_version="v1"} 12838.0
OS Darwin | GPU Apple M1 | source apple-ioreg
CPU 18%  RAM 71%  GPU 3%  GPU mem 412 MiB
```

> **Verify 🔎** Run `python day4/labctl.py status` (Windows `python day4\labctl.py status`): app, receiver, traffic and hw show **running**. The request counter grows each time you repeat the metrics command.

> **If it fails** `FAIL … port 8080 is already used` → an old copy is running: `python day4/labctl.py stop all`, then start again. On a Mac, Jenkins often holds 8080: `brew services stop jenkins-lts`. On a Windows VM the GPU line says “No GPU reading” — normal; CPU and RAM still work.

## Step 3 — Start Prometheus and Alertmanager

**Goal:** Prometheus scrapes every process every 5 seconds and evaluates the alert rules; Alertmanager forwards firing alerts to the receiver.

**MAC · Terminal (zsh)**

```zsh
python day4/labctl.py start prometheus
python day4/labctl.py start alertmanager
python day4/lab4_1_monitoring/monitoring/prom_query.py targets
```

**WINDOWS · PowerShell**

```powershell
python day4\labctl.py start prometheus
python day4\labctl.py start alertmanager
python day4\lab4_1_monitoring\monitoring\prom_query.py targets
```

| Part | What it means |
|---|---|
| `start prometheus` | Runs the native binary with monitoring/prometheus/prometheus.native.yml (all targets on localhost) and alert_rules.yml |
| `start alertmanager` | Runs Alertmanager with alertmanager.native.yml, which sends to http://localhost:9095/ |
| `prom_query.py targets` | Asks Prometheus which targets are up — same command on Mac and Windows |

*Expected output (shape)*

```text
OK    prometheus   http://localhost:9090  pid 2101
OK    alertmanager http://localhost:9093  pid 2108
job             target                health  last error
catalog-llm     localhost:8080        up
drift-monitor   localhost:9101        down    … connection refused
host-hw         localhost:9103        up
llama-server    localhost:8000        up      (down if not started)
quality         localhost:9102        up

4/8 targets up (targets for processes you have not started yet are DOWN - that is fine)
```

Ask Prometheus a real question — requests per second over the last minute:

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/prom_query.py "sum(rate(catalog_requests_total[1m]))"
open http://localhost:9090/targets
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\monitoring\prom_query.py "sum(rate(catalog_requests_total[1m]))"
Start-Process http://localhost:9090/targets
```

*Expected output (shape)*

```text
     24.6000  sum(rate(catalog_requests_total[1m])){}
```

> **Verify 🔎** catalog-llm, quality and host-hw are **up**, and the request rate is close to 25. drift-monitor, ab-proxy, champion and challenger are down until you start them.

> **If it fails** `prometheus binary not found` → repeat Step 0.5. `rate()` returns no data → wait 15 seconds (rate needs two scrapes) and ask again.

## Step 4 — Open the dashboard

**MAC · Terminal (zsh)**

```zsh
open http://localhost:3000/d/catalog-llm-day4
```

**WINDOWS · PowerShell**

```powershell
Start-Process http://localhost:3000/d/catalog-llm-day4
```

| Panel | What to look for now (normal traffic) |
|---|---|
| Requests / s · Tokens / s | About 25 requests/s; prompt and completion tokens per second |
| Error ratio | 0 |
| Latency p50 / p95 / p99 · TTFT p95 | About 50 ms; flat lines |
| Drift PSI · Online accuracy · NEEDS_REVIEW | Empty until Step 5 (drift monitor); accuracy about 1.0 |
| GPU busy % · CPU / RAM % | Your computer right now (GPU low unless llama-server is busy) |
| llama-server tokens/s · requests | Only when your Day 2 llama-server is running (Step 8) |

No Grafana? Use the terminal dashboard (same numbers, refreshes every 5 seconds; this run stops after 3 refreshes):

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/watch_metrics.py --iterations 3
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\monitoring\watch_metrics.py --iterations 3
```

*Expected output (tested)*

```text
time      req/s  tok/s   p50   p95   p99  err% PSIcat PSIlen review   acc
01:01:16   24.5    284    50    50    50   0.0   0.00   0.00     0%  1.00
```

> **Verify 🔎** Requests / s in Grafana (or req/s in the terminal dashboard) is about 25. Set the Grafana time range to “Last 15 minutes” and refresh to 5s if panels look empty.

> **Checkpoint ✅** I can find request rate, p95 latency and error ratio on the dashboard and say what normal looks like.

## Step 5 — Save a reference and start the drift monitor

**Goal:** a snapshot of what normal traffic looks like, and a monitor that compares every 15-second window with it.

> **Concept — PSI.** PSI compares two distributions (reference vs live), bucket by bucket: Σ (live% − ref%) × ln(live% / ref%). Below 0.1 is stable, 0.1–0.2 moderate, above 0.2 is drift. The monitor reads the service’s own metrics, so it needs no access to raw customer text.

![Input drift, output drift and concept drift](images/drift_types.png)

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/drift/drift_monitor.py --save-reference day4/lab4_1_monitoring/drift/reference.json --window 25
python day4/labctl.py start drift --window 15
python day4/labctl.py logs drift -n 3
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\drift\drift_monitor.py --save-reference day4\lab4_1_monitoring\drift\reference.json --window 25
python day4\labctl.py start drift --window 15
python day4\labctl.py logs drift -n 3
```

| Part | What it means |
|---|---|
| `--save-reference … --window 25` | Watches 25 seconds of NORMAL traffic and saves the category and prompt-length distributions |
| `start drift --window 15` | Background monitor: PSI every 15 s, gauges on :9101 |
| `logs drift -n 3` | Last 3 lines of its log |

*Expected output (tested)*

```text
reference saved from 491 requests: day4/lab4_1_monitoring/drift/reference.json
OK    drift        http://localhost:9101  pid 1699
drift monitor: target=http://localhost:8080 window=15s  gauges on :9101/metrics
01:00:58 n= 369  PSI category=0.011  PSI prompt_words=0.020  NEEDS_REVIEW=21%  -> stable
```

> **Verify 🔎** The drift log ends with `-> stable` and the Grafana panel “Drift PSI” shows two lines below 0.1.

## Step 6 — Simulate drift and watch the alert travel

**Goal:** new-season products arrive; PSI jumps, accuracy falls, and two alerts reach the receiver.

**MAC · Terminal (zsh)**

```zsh
python day4/labctl.py restart traffic --scenario drift --rps 25 --duration 900
python day4/labctl.py logs drift -n 2
```

**WINDOWS · PowerShell**

```powershell
python day4\labctl.py restart traffic --scenario drift --rps 25 --duration 900
python day4\labctl.py logs drift -n 2
```

*Expected output (tested, after about 30 s)*

```text
stopped traffic (pid 1686)
OK    traffic      http://localhost:9102  pid 1723
01:01:24 n= 323  PSI category=0.275  PSI prompt_words=0.314  NEEDS_REVIEW=40%  -> DRIFT
```

Prometheus waits for the rule’s `for:` time (1 minute for DataDriftHigh, 2 minutes for OnlineAccuracyLow). Check twice, about a minute apart:

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/prom_query.py alerts
python day4/labctl.py logs receiver -n 5
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\monitoring\prom_query.py alerts
python day4\labctl.py logs receiver -n 5
```

*Expected output (shape)*

```text
PENDING  DataDriftHigh          severity=warning   …
(a minute later)
FIRING   DataDriftHigh          severity=warning   …
FIRING   OnlineAccuracyLow      severity=critical  …
--- receiver ---
01:03:40 [FIRING] DataDriftHigh severity=warning — …
01:04:40 [FIRING] OnlineAccuracyLow severity=critical — …
```

Without Prometheus, the same rules can be checked directly (and the result is posted to the receiver):

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/monitoring/alert_check.py --window 10
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\monitoring\alert_check.py --window 10
```

*Expected output (tested)*

```text
window 10s · 246 requests · req/s 24.6
  ok      HighLatencyP95         p95 latency 50 ms (fires above 500 ms)
  ok      HighErrorRate          error ratio 0.0% (fires above 5%)
  FIRING  DataDriftHigh          max PSI 1.07 (fires above 0.20)
  FIRING  OnlineAccuracyLow      online accuracy 0.61 (fires below 0.85)
sent 2 alert(s) to http://localhost:9095
```

> **Verify 🔎** The receiver log shows **[FIRING] DataDriftHigh**. In Grafana, PSI is far above 0.2, NEEDS_REVIEW rises from about 20% to about 40–55%, online accuracy falls to about 0.6. The file `day4/lab4_1_monitoring/drift/drift_report.json` exists — Lab 4.2 uses it as the retraining trigger.

**What it means.** New products push answers to NEEDS_REVIEW; both the input (prompt length) and output (category mix) distributions move. Drift itself needs no labels; accuracy does — that is why the traffic generator plays a human reviewer.

![SLO, error budget and burn-rate alerts](images/slo_alerts.png)

## Step 7 — Alert drill: errors and slow answers

**Goal:** inject 8% errors and 400 ms extra latency, watch three alerts fire, then restore the service.

**MAC · Terminal (zsh)**

```zsh
python day4/labctl.py restart app --env ERROR_RATE=0.08 --env LATENCY_SPIKE_MS=400
python day4/labctl.py restart traffic --scenario normal --rps 25 --duration 600
python day4/lab4_1_monitoring/monitoring/alert_check.py --window 12
```

**WINDOWS · PowerShell**

```powershell
python day4\labctl.py restart app --env ERROR_RATE=0.08 --env LATENCY_SPIKE_MS=400
python day4\labctl.py restart traffic --scenario normal --rps 25 --duration 600
python day4\lab4_1_monitoring\monitoring\alert_check.py --window 12
```

| Part | What it means |
|---|---|
| `--env ERROR_RATE=0.08` | The service fails 8% of requests with HTTP 500 (fault injection) |
| `--env LATENCY_SPIKE_MS=400` | Adds 400 ms to every answer |
| `restart traffic --scenario normal` | Back to normal products so only errors/latency change |

*Expected output (tested)*

```text
OK    app          http://localhost:8080  pid 1740  MODEL_VERSION=v1 ERROR_RATE=0.08 LATENCY_SPIKE_MS=400
  FIRING  HighLatencyP95         p95 latency 1000 ms (fires above 500 ms)
  FIRING  HighErrorRate          error ratio 9.5% (fires above 5%)
  FIRING  ErrorBudgetFastBurn    error-budget burn 95.2x (fires above 14.4x, SLO 99.9%)
sent 3 alert(s) to http://localhost:9095
```

Find one failed request in the structured logs, then restore the healthy service:

**MAC · Terminal (zsh)**

```zsh
python day4/labctl.py logs app -n 200 | grep -m1 '"level": "ERROR"'
python day4/labctl.py restart app
```

**WINDOWS · PowerShell**

```powershell
python day4\labctl.py logs app -n 200 | Select-String '"level": "ERROR"' | Select-Object -First 1
python day4\labctl.py restart app
```

*Expected output (tested)*

```text
{"ts": "…", "level": "ERROR", "msg": "request failed", "model_version": "v1", "request_id": "req-187753a19e", "error": "simulated backend failure (out of memory)"}
OK    app          http://localhost:8080  pid 1766  MODEL_VERSION=v1
```

> **Verify 🔎** Within 1–2 minutes `prom_query.py alerts` lists HighLatencyP95 and HighErrorRate as FIRING, and the receiver log shows them. After `restart app` the error ratio panel returns to 0 and the alerts resolve (the receiver prints [RESOLVED]).

> **Checkpoint ✅** I can explain the path rule → Prometheus → Alertmanager → receiver, and why a JSON log with request_id helps the on-call engineer.

## Step 8 — See your GPU and a real LLM in the dashboard

**Goal:** load your Day 2 llama-server and watch tokens/s and GPU busy % rise — on an Apple GPU or any Windows GPU.

Make sure llama-server runs in **T2** (Step 0.9). Then in T1:

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/llm_load.py --n 60 --concurrency 4
python day4/lab4_1_monitoring/monitoring/prom_query.py "max(host_gpu_utilization_percent)"
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\llm_load.py --n 60 --concurrency 4
python day4\lab4_1_monitoring\monitoring\prom_query.py "max(host_gpu_utilization_percent)"
```

*Expected output (shape — depends on your GPU and model)*

```text
60 ok, 0 errors in 38.2s | 112.4 generated tokens/s overall | p50 2.41s  p95 3.90s
     63.0000  {}
```

| What you measure today | Laptop source | Production NVIDIA equivalent (reference) |
|---|---|---|
| GPU busy % | `host_gpu_utilization_percent` (ioreg / Windows counters) | DCGM_FI_DEV_GPU_UTIL |
| GPU memory used | `host_gpu_memory_used_bytes` | DCGM_FI_DEV_FB_USED |
| Generated tokens/s | `rate(llamacpp:tokens_predicted_total[1m])` | vllm generation tokens counter |
| Requests waiting | `llamacpp:requests_deferred` | vllm:num_requests_waiting |

> **Verify 🔎** While llm_load runs, Grafana “GPU busy %” and “llama-server tokens/s” rise. Cross-check: Mac Activity Monitor → Window → GPU History; Windows Task Manager → Performance → GPU. On a Windows VM without a GPU, CPU rises instead.

## Step 9 (optional / instructor demo) — Ray Serve, Spark and high availability

### Ray Serve autoscaling (port 8300)

**MAC · Terminal (zsh)**

```zsh
python day4/lab4_1_monitoring/ray_serve/serve_app.py --once
```

**WINDOWS · PowerShell**

```powershell
python day4\lab4_1_monitoring\ray_serve\serve_app.py --once
```

*Expected output (tested)*

```text
Ray Serve running on http://localhost:8300  (Ctrl+C to stop)
{"category":"Water bottle","replica":"lnish6wh"}
```

### Feature pipeline: Spark (Java 17) or pandas (no Java)

**MAC · Terminal (zsh)**

```zsh
cd day4/lab4_1_monitoring/spark
python make_requests.py 3000
python preprocess_pandas.py --input requests.jsonl
python preprocess_spark.py --input requests.jsonl
cd ../../..
```

**WINDOWS · PowerShell**

```powershell
cd day4\lab4_1_monitoring\spark
python make_requests.py 3000
python preprocess_pandas.py --input requests.jsonl
python preprocess_spark.py --input requests.jsonl
cd ..\..\..
```

*Expected output (tested — last rows)*

```text
2026-12-03 challenger       195          4.230769    0.476923         1.000000            0.138462
2026-12-03   champion       164          4.158537    0.500000         0.713415            0.414634
3000 clean requests, 16 daily rows in 0.1s -> out/features_pandas/daily.csv
wrote out/features/daily.csv (pandas; Parquet skipped)      # Spark with --local-write (default on Windows)
```

Both engines produce the same columns: requests, average prompt words, unit share, acceptance rate and NEEDS_REVIEW ratio per day and variant. On Windows, Spark writes the small result with pandas because writing Parquet needs extra Hadoop files.

### High availability on a laptop cluster (Docker Desktop Kubernetes or kind from Day 3)

**MAC · Terminal (zsh)**

```zsh
kubectl apply -f day4/lab4_1_monitoring/k8s/ha-catalog.yaml
kubectl get pods,pdb -o wide
```

**WINDOWS · PowerShell**

```powershell
kubectl apply -f day4\lab4_1_monitoring\k8s\ha-catalog.yaml
kubectl get pods,pdb -o wide
```

Shows 3 replicas, a PodDisruptionBudget and topology spread (ScheduleAnyway, so it also runs without zones). Needs the `catalog-llm:v1` image in the cluster from Day 3. KubeRay manifests (`raycluster.yaml`, `rayjob-finetune.yaml`) are CPU-only laptop versions for the instructor demo.

![PDB, spread and graceful shutdown keep inference available](images/ha_k8s.png)

## Lab 4.1 worksheet

| Measure | Normal traffic | Drift traffic |
|---|---|---|
| req/s · tokens/s |  |  |
| p50 / p95 / p99 (ms) |  |  |
| PSI category / prompt_words |  |  |
| NEEDS_REVIEW ratio |  |  |
| Online accuracy |  |  |
| Alerts fired (name, time to receiver) |  |  |
| GPU busy % during llm_load |  |  |

1. Why do we need human labels to measure accuracy, but not to measure drift?
2. PSI 0.55 on category but accuracy still 0.9 — possible? What would you do?
3. What does an error-budget burn rate of 14.4× mean for a 99.9% SLO?
4. Ray Train with 1 vs 2 workers: what changed in samples/s per worker and total time? Why?
5. Which panel would you put on the on-call engineer’s first screen, and why?

# 6. Lab 4.2 — A/B test, bandit and the retraining workflow

**What you build:** a challenger model learned from human-reviewed labels, an A/B test through a proxy with simulated shoppers, a bandit, and a governed retraining pipeline that will not promote without evidence and a named approver.

![Lab 4.2: learn → A/B → analyse → retrain → validate → register → approve → promote](images/lab42_arch.png)

> **Lab 4.2 runs inside its own folder.** Do this once: Mac `cd day4/lab4_2_experiments` · Windows `cd day4\lab4_2_experiments`. From here, labctl is `python ../labctl.py` (Mac) or `python ..\labctl.py` (Windows). Lab 4.1 processes can keep running; they use different ports.

**MAC · Terminal (zsh)**

```zsh
cd day4/lab4_2_experiments
```

**WINDOWS · PowerShell**

```powershell
cd day4\lab4_2_experiments
```

## Step 1 — Learn the challenger from reviewed labels

**Goal:** a rules file `models/rules_v3.json` learned from 400 human-reviewed examples.

> **Concept — retraining a rule-based model.** Our lab model is rules, so “training” means finding words that reliably predict a category. A real system fine-tunes the LLM on the same reviewed data (Ray Train + LoRA). The workflow around it — data, validation, registry, approval — is identical.

**MAC · Terminal (zsh)**

```zsh
python retrain/learn_rules.py --labels data/hitl_labels_week1.jsonl --out models/rules_v3.json
```

**WINDOWS · PowerShell**

```powershell
python retrain\learn_rules.py --labels data\hitl_labels_week1.jsonl --out models\rules_v3.json
```

*Expected output (tested)*

```text
learned 64 rules from 400 reviewed labels -> models/rules_v3.json
  rules per category: Apparel=19, Electronics=20, Snacks=10, Water bottle=15
```

> **Verify 🔎** Mac `ls models` · Windows `dir models` shows `rules_v3.json`.

## Step 2 — Start champion and challenger, then the A/B proxy

**MAC · Terminal (zsh)**

```zsh
python ../labctl.py start variants --version v3 --rules models/rules_v3.json
python ../labctl.py start proxy --mode ab --split 0.5
```

**WINDOWS · PowerShell**

```powershell
python ..\labctl.py start variants --version v3 --rules models/rules_v3.json
python ..\labctl.py start proxy --mode ab --split 0.5
```

| Part | What it means |
|---|---|
| `start variants` | Champion v1 on :8081 and challenger v3 on :8082 (v3 adds the learned rules) |
| `--mode ab --split 0.5` | Proxy on :8090 sends each shopper to one variant, 50/50, always the same variant for the same user (sticky) |

*Expected output (tested)*

```text
OK    champion     http://localhost:8081  pid 2640  MODEL_VERSION=v1
OK    challenger   http://localhost:8082  pid 2646  MODEL_VERSION=v3
OK    proxy        http://localhost:8090  pid 2653
```

Check both versions and the empty experiment:

**MAC · Terminal (zsh)**

```zsh
curl -s localhost:8081/v1/models
curl -s localhost:8082/v1/models
curl -s localhost:8090/stats
```

**WINDOWS · PowerShell**

```powershell
Invoke-RestMethod http://localhost:8081/v1/models | ConvertTo-Json -Depth 4
Invoke-RestMethod http://localhost:8082/v1/models | ConvertTo-Json -Depth 4
Invoke-RestMethod http://localhost:8090/stats | ConvertTo-Json -Depth 4
```

*Expected output (tested, Mac form)*

```text
{"object":"list","data":[{"id":"catalog-llm","version":"v1","extra_rules":0}]}
{"object":"list","data":[{"id":"catalog-llm","version":"v3","extra_rules":64}]}
{"mode":"ab","variants":{"champion":{"served":0,…},"challenger":{"served":0,…}}}
```

> **Verify 🔎** Port 8081 says version v1 with 0 extra rules; 8082 says v3 with 64 extra rules.

## Step 3 — Simulate shoppers and analyse the A/B test

**MAC · Terminal (zsh)**

```zsh
python ab_proxy/simulate_users.py --n 2000
python ab_proxy/analyze_ab.py
```

**WINDOWS · PowerShell**

```powershell
python ab_proxy\simulate_users.py --n 2000
python ab_proxy\analyze_ab.py
```

| Part | What it means |
|---|---|
| `simulate_users.py --n 2000` | 400 synthetic shoppers send 2,000 questions through the proxy and accept or reject each answer (the reward) |
| `analyze_ab.py` | Compares accept rates with a confidence interval and a z-test, and checks the latency and error guardrails from governance/sla.yaml |

*Expected output (tested)*

```text
done: 2000 requests, 0 errors
  champion    served=  948 share=0.47 reward_rate=0.695
  challenger  served= 1052 share=0.53 reward_rate=0.897
variant     version requests feedback accept rate          95% CI  p50 ms  p95 ms  errors
champion         v1      948      948       0.695 [0.665, 0.724]      44      51   0.00%
challenger       v3     1052     1052       0.897 [0.878, 0.914]      45      51   0.00%

  PASS  enough data        >= 300 feedback per variant
  PASS  challenger better  lift +0.202
  PASS  significant        p = 1.1e-29 (alpha 0.05)
  PASS  latency guardrail  challenger p95 51 ms <= 500 ms
  PASS  error guardrail    0.00% vs 0.00%

DECISION: promote challenger (after human sign-off)
```

> **Verify 🔎** The last line says DECISION: promote challenger, and `results/ab_decision.json` exists (Mac `ls results` · Windows `dir results`).

![Champion vs challenger through a proxy](images/ab_test.png)

**Poll 4.2-A** Challenger accept rate is higher but p = 0.20. What do you do?

- A. Promote — it is higher
- B. Keep testing or stop: not significant
- C. Roll back the champion
- D. Lower alpha to 0.25

## Step 4 — Multi-armed bandit

**Goal:** see traffic move to the better variant automatically while the experiment learns.

**MAC · Terminal (zsh)**

```zsh
python ../labctl.py restart proxy --mode bandit --log results/bandit_log.jsonl
python ab_proxy/simulate_users.py --n 1500 --seed 5
```

**WINDOWS · PowerShell**

```powershell
python ..\labctl.py restart proxy --mode bandit --log results/bandit_log.jsonl
python ab_proxy\simulate_users.py --n 1500 --seed 5
```

*Expected output (tested)*

```text
OK    proxy        http://localhost:8090  pid 1858
  champion    served=   35 share=0.02 reward_rate=0.629
  challenger  served= 1465 share=0.98 reward_rate=0.906
```

> **Verify 🔎** The challenger’s share is far above 0.5. Trade-off: a bandit wastes less traffic on the worse variant but gives weaker statistics for the loser — use A/B for decisions you must defend, bandits for fast optimisation.

![Thompson sampling shifts traffic to the better variant](images/bandit.png)

## Step 5 — Retraining workflow, first run (no approver yet)

**Goal:** run the 7-stage pipeline and watch it stop at the human approval gate.

**MAC · Terminal (zsh)**

```zsh
python ../labctl.py stop proxy
python retrain/retrain_pipeline.py --trigger drift --labels data/hitl_labels_week1.jsonl data/hitl_labels_week2.jsonl --version v4
```

**WINDOWS · PowerShell**

```powershell
python ..\labctl.py stop proxy
python retrain\retrain_pipeline.py --trigger drift --labels data\hitl_labels_week1.jsonl data\hitl_labels_week2.jsonl --version v4
```

| Part | What it means |
|---|---|
| `--trigger drift` | Retrain only if Lab 4.1’s drift_report.json shows PSI above the policy threshold (retrain/policy.yaml) |
| `--labels …week1 …week2` | Human-reviewed examples from two weeks |
| `--version v4` | Name of the candidate |

*Expected output (tested; TRIGGER lines depend on your Lab 4.1 drift report)*

```text
=== 1/7 TRIGGER ===
drift report: PSI=1.07 (policy: retrain above 0.2)
=== 2/7 DATA (human-in-the-loop labels) ===
1000 labels, 940 reviewed by humans (policy minimum 200)
=== 3/7 TRAIN ===
candidate v4: 76 learned rules -> models/rules_v4.json
=== 4/7 VALIDATE (held-out eval set, per slice) ===
slice     champion  candidate
normal       1.000      1.000
drift        0.257      0.957
all          0.628      0.978
  PASS  no regression on normal slice
  PASS  gain on drift slice
  PASS  overall accuracy
=== 5/7 REGISTER ===
[local JSON] registered catalog-llm version 1  image=rules:rules_v4.json
=== 6/7 APPROVE (human sign-off) ===
waiting for a reviewer: re-run with --approved-by <name> after reading the run record
RUN AWAITING_APPROVAL — record: retrain/runs/2026….json
```

> **Verify 🔎** The run ends with **AWAITING_APPROVAL** and a run record exists in `retrain/runs/`. Open it: it lists the trigger, data, metrics per slice and registry version — the lineage an auditor asks for.

> **If it says RUN NOT_TRIGGERED** There is no drift report (Lab 4.1 Step 6 not done on this computer). Use `--trigger manual` instead of `--trigger drift` and continue.

## Step 6 — Approve, then try to promote

**MAC · Terminal (zsh)**

```zsh
python retrain/retrain_pipeline.py --trigger drift --labels data/hitl_labels_week1.jsonl data/hitl_labels_week2.jsonl --version v4 --approved-by <your-name> --promote
```

**WINDOWS · PowerShell**

```powershell
python retrain\retrain_pipeline.py --trigger drift --labels data\hitl_labels_week1.jsonl data\hitl_labels_week2.jsonl --version v4 --approved-by <your-name> --promote
```

Replace `<your-name>` with your first name (no spaces). It is recorded as the approver.

*Expected output (tested)*

```text
=== 6/7 APPROVE (human sign-off) ===
approved by asha
[local JSON] catalog-llm version 1 is now 'challenger' (approved by asha)
=== 7/7 PROMOTE ===
the A/B decision is for challenger v3, not v4 — run the A/B test with v4 first
RUN CHALLENGER_READY — record: retrain/runs/….json
```

> **Verify 🔎** The pipeline refuses to promote: the only A/B evidence is for v3. This version-mismatch stop is a governance control, not an error.

## Step 7 — A/B test v4, then promote

**MAC · Terminal (zsh)**

```zsh
python ../labctl.py restart variants --version v4 --rules models/rules_v4.json
python ../labctl.py start proxy --mode ab --split 0.5 --log results/ab_log_v4.jsonl
python ab_proxy/simulate_users.py --n 1200 --seed 9
python ab_proxy/analyze_ab.py --log results/ab_log_v4.jsonl
python retrain/retrain_pipeline.py --trigger drift --labels data/hitl_labels_week1.jsonl data/hitl_labels_week2.jsonl --version v4 --approved-by <your-name> --promote
python registry/registry.py list
```

**WINDOWS · PowerShell**

```powershell
python ..\labctl.py restart variants --version v4 --rules models/rules_v4.json
python ..\labctl.py start proxy --mode ab --split 0.5 --log results/ab_log_v4.jsonl
python ab_proxy\simulate_users.py --n 1200 --seed 9
python ab_proxy\analyze_ab.py --log results/ab_log_v4.jsonl
python retrain\retrain_pipeline.py --trigger drift --labels data\hitl_labels_week1.jsonl data\hitl_labels_week2.jsonl --version v4 --approved-by <your-name> --promote
python registry\registry.py list
```

*Expected output (tested — key lines)*

```text
OK    challenger   http://localhost:8082  pid 1893  MODEL_VERSION=v4
DECISION: promote challenger (after human sign-off)
=== 7/7 PROMOTE ===
[local JSON] catalog-llm version 1 is now 'production' (approved by asha)
RUN PROMOTED — record: retrain/runs/….json
ver  artifact                   git        acc all  drift  aliases
  1  rules:rules_v4.json        local         0.98   0.96  challenger, production
```

> **Verify 🔎** The run ends with **RUN PROMOTED** and the registry shows the `production` alias on version 1 (rules_v4). Rollback is one command: `python registry/registry.py rollback --alias production`.

![The continuous-improvement loop](images/retrain_loop.png)

## Step 8 — Design deliverable and clean finish

Write 5–8 lines in `worksheet.md`: what triggers retraining in your team, who approves, which offline gates and online guardrails you use, and how you roll back. Then stop everything:

**MAC · Terminal (zsh)**

```zsh
cd ../..
python day4/labctl.py stop all
python day4/labctl.py status
```

**WINDOWS · PowerShell**

```powershell
cd ..\..
python day4\labctl.py stop all
python day4\labctl.py status
```

*Expected output (tested)*

```text
stopped champion (pid 1887)
stopped challenger (pid 1893)
all Day 4 lab processes stopped
name         port   pid      state     url
app          8080   -        stopped
…
```

> **Verify 🔎** Every row says **stopped**. Grafana keeps running as a service (that is fine); stop it with `brew services stop grafana` (Mac) or `Stop-Service Grafana` (Windows, admin) if you want.

> **Checkpoint ✅** Lab 4.2 done: I ran an A/B test and a bandit, and the retraining pipeline promoted v4 only after evidence for v4 and a named approver.

## Lab 4.2 worksheet

| Measure | v1 (champion) | v3 | v4 |
|---|---|---|---|
| Accept rate (95% CI) |  |  |  |
| p95 latency (ms) |  |  |  |
| Accuracy normal / drift slice |  |  |  |
| Bandit traffic share |  |  |  |
| Registry alias |  |  |  |

1. Why did the pipeline refuse to promote v4 after Step 6?
2. Which guardrail would stop a challenger that is more accurate but twice as slow?
3. When would you choose a bandit over a fixed 50/50 A/B test?
4. What does the run record give an auditor six months later?

# 7. LLMOps governance framework (Module 4.2)

The files live in `day4/lab4_2_experiments/governance/`. Open them during the module; the lab already used them (the SLA guardrails in `analyze_ab.py`, the approver in the retraining pipeline).

## 7.1 SLA (governance/sla.yaml)

| Commitment | Value (lab) | Measured by |
|---|---|---|
| Availability | 99.9% of requests succeed over 30 days (error budget ≈ 43 min/month) | HighErrorRate, ErrorBudgetFastBurn |
| Latency | p95 ≤ 500 ms, p99 ≤ 1500 ms | HighLatencyP95 |
| Time to first token | p95 ≤ 300 ms | TTFT p95 panel |
| Quality | online accuracy ≥ 0.85 · NEEDS_REVIEW ≤ 25% · PSI ≤ 0.20 | OnlineAccuracyLow, NeedsReviewSpike, DataDriftHigh |
| Owners | platform-team (service) · ml-quality-team (quality) | on-call rota |

## 7.2 Approval workflow (RACI)

| Step | Responsible | Accountable | Evidence |
|---|---|---|---|
| Retrain triggered | Pipeline | ML engineer on duty | run record retrain/runs/*.json |
| Offline validation | Pipeline | ML quality lead | slice metrics, gates PASS |
| Sign-off for A/B | Model owner | Product owner | `--approved-by` in run record + registry |
| A/B decision | Data scientist | Product owner | results/ab_decision.json |
| Promote | Release manager | Product owner | registry alias history |
| Rollback | SRE on call | Service owner | incident ticket, alias history |

Rules: no production traffic without a named approver; the approver is not the person who trained the candidate (four-eyes); licence or base-model changes need Legal; thresholds change only by pull request.

## 7.3 Incident response playbook

| SEV | Example | Response |
|---|---|---|
| 1 | Service down, burn rate > 14×, harmful or leaked output | 15 min, 24×7: on-call SRE + model owner + comms |
| 2 | p95 above SLO for 15 min, accuracy < 0.85 | 1 h: on-call SRE + ML engineer |
| 3 | Drift warning only, NEEDS_REVIEW spike, cost anomaly | Next business day: ML engineer |

1. **Detect** — the alert reaches the receiver/pager; acknowledge.
2. **Triage** — dashboard: which SLO, since when, which model version.
3. **Mitigate** — fastest safe action first: rollback, route to champion, scale, rate-limit.
4. **Communicate** — updates every 30 min for SEV1.
5. **Resolve** — SLOs normal for 30 min; then a blameless post-incident review.

## 7.4 Governance checklist (open-weight deployment)

| Group | Examples of items |
|---|---|
| Model and licence | exact revision + licence recorded; model card; weights from a trusted source (safetensors, checksum) |
| Data | provenance; PII redaction before logging; evaluation data versioned |
| Evaluation and safety | golden set per slice; prompt-injection and jailbreak tests; bias review |
| Operations | SLA + dashboards + alerts live; rollback tested; capacity plan; on-call |
| Approval and audit | named approvers; registry version with commit, data, eval report and approver; audit logs with model version |

# 8. Practice exercises

Do at least four. Each one reuses the commands from the labs; answers are in the instructor section.

1. **Workers vs speed.** Run Step 4.1-1 with `--workers 1` and `--workers 2`. Record total time and samples/s per worker. Explain the difference.
2. **Apple GPU training (Mac).** Run `finetune_ray.py --no-ray --device mps --epochs 5` and `--device cpu`. Compare time. When does the GPU stop helping for a tiny model?
3. **Your own alert.** Add a rule `NeedsReviewHigh` with `catalog_needs_review_ratio > 0.3` for 30s to `alert_rules.yml`, then `python day4/labctl.py restart prometheus`, run drift traffic and see it fire with `prom_query.py alerts`.
4. **Write PromQL.** With `prom_query.py`, find p99 latency, tokens/s per kind, and the share of NEEDS_REVIEW answers in the last minute.
5. **Slow but accurate.** In Lab 4.2, restart the challenger with extra latency: `python ../labctl.py restart challenger --version v3 --rules models/rules_v3.json --env LATENCY_SPIKE_MS=600`, run 1,000 shoppers through the A/B proxy and analyse. Which guardrail fails, and what is the decision?
6. **Canary.** Run the proxy with `--split 0.1` and 2,000 users. How many requests did the challenger get? Why is significance harder?
7. **Shadow mode.** Run `--mode shadow`. What does the user see? What is logged for the challenger?
8. **Rollback drill.** After the promotion in Step 4.2-7, run `python registry/registry.py rollback --alias production` and `list`. What changed?
9. **Real LLM load.** Run `llm_load.py` with concurrency 1, 4 and 8 against llama-server. Plot tokens/s and p95 latency. Where does latency start to rise faster than throughput?
10. **Spark vs pandas.** Generate 20,000 requests and time both pipelines. Why is Spark slower here, and when would it win?

# 9. Assignment and rubric

**Task (2–3 pages or 8 slides):** design the operate-and-improve loop for one LLM service in your team, using today’s tools as the reference implementation.

- Monitoring: 6 metrics you would put on the first dashboard, with the alert rule and `for:` time for three of them.
- Drift and quality: what you measure without labels, what needs labels, and how you get labels (human-in-the-loop).
- Experiments: A/B, canary or bandit — which, with the decision rule and guardrails.
- Retraining: trigger, data minimum, offline gates, approver, promotion and rollback.
- Governance: SLA numbers, incident severities, and five checklist items you would enforce first.

| Criterion | Excellent (4) | Adequate (2–3) | Weak (0–1) |
|---|---|---|---|
| Monitoring and alerts (25%) | Metrics map to SLOs; rules have sensible thresholds and for: times | Good metrics, vague rules | Generic list |
| Drift and quality (20%) | Clear split label-free vs labelled; labelling plan | Mentions drift and accuracy | Missing |
| Experiment design (20%) | Decision rule, sample size thinking, guardrails | A/B described | No decision rule |
| Retraining and governance (25%) | Gates, approver, rollback, audit trail | Pipeline described | Ad hoc |
| Clarity (10%) | Diagram + concise text | Readable | Hard to follow |

# 10. Troubleshooting

## 10.1 Both Mac and Windows

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: prometheus_client` (or fastapi, ray…) | Wrong Python (conda base / no .venv) | Mac: `conda deactivate`, `source .venv/bin/activate` · Windows: `.\.venv\Scripts\Activate.ps1`; then `pip install -r day4/setup/requirements-day4.txt` |
| `FAIL … port 8080 is already used` | Old lab process, Jenkins, Day 3 app | `python day4/labctl.py stop all`; Mac `lsof -i :8080`; Windows `Get-NetTCPConnection -LocalPort 8080` |
| labctl says `exited` for a process | It crashed or finished (traffic ends after --duration) | `python day4/labctl.py logs <name>`; start it again |
| Grafana panels “No data” | Prometheus not started, wrong time range, or data source not added | `labctl start prometheus`; time range Last 15 min; repeat Step 0.6 |
| `prom_query.py targets`: target DOWN | That process is not running | Start it with labctl; llama-server/ab-proxy may stay down — fine |
| Alerts never reach the receiver | Receiver or Alertmanager not running; `for:` time not passed | `labctl status`; wait 1–2 min; `prom_query.py alerts`; use `alert_check.py` as a check |
| Drift monitor says “no traffic in window” | Traffic generator finished | `labctl restart traffic --scenario normal --duration 900` |
| `RUN NOT_TRIGGERED` in Lab 4.2 | No drift report from Lab 4.1 | Use `--trigger manual` |
| Ray: “Ray is not available” or hangs at start | Ray not installed / blocked by security software | `finetune_ray.py --no-ray`; `ray stop --force`; try `--workers 1` |
| `rate()` / dashboards empty right after start | Rate needs at least two scrapes | Wait 15–20 s |

## 10.2 Mac only

| Symptom | Fix |
|---|---|
| Prompt shows `(base) (.venv)` | `conda deactivate` until `(base)` is gone; to stop it permanently: `conda config --set auto_activate_base false` |
| `brew: command not found` | Install Homebrew from https://brew.sh, then `eval "$(/opt/homebrew/bin/brew shellenv)"` |
| Grafana not on :3000 | `brew services restart grafana`; check `brew services list` |
| `java -version` still old / not found | `export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"` in this window (add to ~/.zshrc to keep) |
| GPU panel flat at 0 | Normal when idle; run `llm_load.py`; check Activity Monitor → Window → GPU History |
| Port 8080 taken by Jenkins | `brew services stop jenkins-lts` |

## 10.3 Windows only

| Symptom | Fix |
|---|---|
| “running scripts is disabled on this system” | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in this window |
| `winget` not found | Install “App Installer” from Microsoft Store, or install Grafana OSS from grafana.com (MSI) |
| Grafana not on :3000 | Administrator PowerShell: `Start-Service Grafana`; check `Get-Service Grafana` |
| Firewall pop-up for prometheus.exe or python.exe | Allow on **Private** networks only (everything listens on 127.0.0.1 anyway) |
| Prometheus zip download fails (proxy) | Download the zips from https://prometheus.io/download/ in a browser into `day4\tools`, unzip, run `setup_monitoring.py versions` |
| GPU reading “none” on a remote lab VM | VMs often have no GPU (Microsoft Hyper-V Video); CPU/RAM panels still work |
| Spark: `winutils` / `HADOOP_HOME` errors | Use `--local-write` (default on Windows) or `preprocess_pandas.py` |
| `curl` behaves differently | Use the PowerShell lines in this guide (`Invoke-RestMethod`, `Invoke-WebRequest -UseBasicParsing`) or the Python helpers `prom_query.py` / labctl |

# 11. Command reference (side by side)

| Task | Mac (zsh) | Windows (PowerShell) |
|---|---|---|
| Activate Python | `source .venv/bin/activate` | `.\.venv\Scripts\Activate.ps1` |
| Readiness check | `python day4/setup/check_env_day4.py` | `python day4\setup\check_env_day4.py` |
| Start / stop / status | `python day4/labctl.py start app` · `stop all` · `status` | `python day4\labctl.py start app` · `stop all` · `status` |
| Logs | `python day4/labctl.py logs drift -n 5` | `python day4\labctl.py logs drift -n 5` |
| Alert drill | `python day4/labctl.py restart app --env ERROR_RATE=0.08` | `python day4\labctl.py restart app --env ERROR_RATE=0.08` |
| Query Prometheus | `python day4/lab4_1_monitoring/monitoring/prom_query.py alerts` | `python day4\lab4_1_monitoring\monitoring\prom_query.py alerts` |
| Open a page | `open http://localhost:9090` | `Start-Process http://localhost:9090` |
| Read metrics | `curl -s localhost:8080/metrics \| grep catalog_` | `(Invoke-WebRequest -UseBasicParsing http://localhost:8080/metrics).Content` |
| Who uses a port | `lsof -i :8080` | `Get-NetTCPConnection -LocalPort 8080` |
| Set a variable | `export LLM_BASE_URL=http://localhost:8000/v1` | `$env:LLM_BASE_URL = "http://localhost:8000/v1"` |
| Grafana service | `brew services start grafana` | `Start-Service Grafana` (admin) |
| Stop everything | `python day4/labctl.py stop all` | `python day4\labctl.py stop all` |

# 12. Knowledge check

**Poll Q1** Prometheus collects metrics by…

- A. services pushing to it
- B. scraping /metrics endpoints on a schedule
- C. reading log files
- D. querying Grafana

**Poll Q2** PSI = 0.35 between reference and live categories means…

- A. stable
- B. moderate shift
- C. significant drift
- D. the model is wrong

**Poll Q3** Why does the A/B pipeline refuse to promote v4 after Step 6?

- A. v4 failed validation
- B. no approver
- C. the A/B evidence is for v3
- D. the registry is full

**Poll Q4** On a Mac, which tool reports Apple GPU busy % to Prometheus today?

- A. DCGM exporter
- B. nvidia-smi
- C. hw_exporter.py (ioreg)
- D. Grafana

**Poll Q5** A 99.9% SLO with burn rate 14.4× for one hour uses about…

- A. 0.1% of the monthly budget
- B. 2% of the monthly budget
- C. 14.4% of requests
- D. the whole budget

**Poll Q6** Ray Train with 2 workers on 2,000 samples gives each worker…

- A. 2,000 samples
- B. about 1,000 samples
- C. a GPU
- D. a copy of Prometheus

**Poll Q7** Which alert needs human labels to compute?

- A. HighLatencyP95
- B. DataDriftHigh
- C. OnlineAccuracyLow
- D. HighErrorRate

**Poll Q8** A bandit is better than a fixed A/B test when…

- A. you need a defensible significance test for the loser
- B. you want to waste less traffic on the worse variant
- C. you have no metrics
- D. latency matters

## 12.1 Answers

| Q | Answer | Why |
|---|---|---|
| 1 | B. scraping /metrics endpoints on a schedule | Prometheus pulls (scrapes) each target every scrape_interval (5 s today). |
| 2 | C. significant drift | Above 0.2 is significant drift; it says the data changed, not that answers are wrong — accuracy needs labels. |
| 3 | C. the A/B evidence is for v3 | Evidence must match the version being promoted. |
| 4 | C. hw_exporter.py (ioreg) | DCGM and nvidia-smi exist only for NVIDIA GPUs; hw_exporter reads the Apple GPU through ioreg. |
| 5 | B. 2% of the monthly budget | 14.4 × 1 h ÷ 720 h ≈ 2%. |
| 6 | B. about 1,000 samples | Data-parallel: each worker reads its own shard. |
| 7 | C. OnlineAccuracyLow | Accuracy needs the true answer; the traffic generator plays the reviewer. |
| 8 | B. you want to waste less traffic on the worse variant | Bandits exploit the leader while learning. |

## 12.2 Pre/post-test wording (cloud-agnostic)

Some supplied pre/post-test items mention Azure Monitor, Application Insights or Azure ML. Use open-source wording instead: “a metrics database such as Prometheus”, “dashboards such as Grafana”, “an alert router such as Alertmanager”, “a model registry such as MLflow”, “distributed tracing such as OpenTelemetry”.

# 13. Instructor section

## 13.1 Run of show (demos on the instructor’s Mac)

| Clock | Segment | What you show | Fallback |
|---|---|---|---|
| 0:00 | Welcome, recap | Day 3 recap, poll 4.0, running case | — |
| 0:15 | Module 4.1 + Demo A | labctl start app/receiver/hw/traffic → Prometheus targets → Grafana → drift → alert in receiver | watch_metrics.py + alert_check.py |
| 0:55 | Scale + Demo B | Ray Train 2 workers; --no-ray --device mps; Ray Serve on :8300; Spark vs pandas; HA manifest on Docker Desktop K8s | Slides; recorded GPU-cluster screenshots as reference |
| 1:30 | Lab 4.1 | Participants Steps 1–7 (8 optional) | Pair up; SME helps with Lab 0 issues |
| 2:10 | Module 4.2 + Demo C | A/B, bandit, retraining pipeline stops at approval and at version mismatch | Recorded run records |
| 2:45 | Governance | SLA, RACI, incident playbook, checklist | — |
| 3:05 | Lab 4.2 | Participants Steps 1–8 | Use --trigger manual |
| 3:35 | Wrap-up | Troubleshooting, quiz, takeaways, 4-day recap | — |

## 13.2 Pre-flight (day before, on the demo Mac and one Windows PC)

1. `git pull`; `python day4/setup/check_env_day4.py` → READY on both machines.
2. Run Lab 4.1 Steps 2–7 and Lab 4.2 Steps 1–8 end-to-end once; then `labctl stop all`.
3. Grafana: dashboard imported, time range Last 15 minutes, refresh 5s; password stored in your password manager (never on screen).
4. Day 2 llama-server model already downloaded (option 1) so Step 8 works offline.
5. Ray: run Step 1 once so the first-run Ray start-up cost is paid before class.
6. Close Jenkins / other services on 8080–9103; Docker Desktop not required.
7. Share the run card (below) in chat 10 minutes before Lab 4.1.

## 13.3 Run card template (paste in chat)

*Run card*

```text
Day 4 labs — Mac + Windows
Repo: cd to walmart-genai-platform-eng, git pull, activate .venv
Check: python day4/setup/check_env_day4.py   (Windows: day4\setup\...)
Start: python day4/labctl.py start app | receiver | hw | traffic | prometheus | alertmanager
Look: http://localhost:9090/targets   http://localhost:3000/d/catalog-llm-day4
Help: python day4/labctl.py status   and   python day4/labctl.py logs <name>
End: python day4/labctl.py stop all
Never paste passwords or tokens in chat.
```

## 13.4 Answers to worksheets and exercises (short)

- Labels vs drift: drift compares distributions of inputs/outputs (no truth needed); accuracy needs the true category.
- PSI 0.55 with accuracy 0.9: possible when new inputs are still handled well — watch, sample-label more, do not retrain blindly.
- Burn 14.4× for 1 h on a 99.9% SLO ≈ 2% of the monthly budget — page someone.
- 1 vs 2 workers: per-worker throughput similar or lower (overhead), total work split; benefit grows with data/model size.
- Promotion refused: A/B evidence was for v3, not v4 — evidence must match the version.
- Slow-but-accurate challenger: the latency guardrail (p95 ≤ SLA) blocks it.
- Canary 10%: about 200 challenger requests from 2,000 — wider confidence interval, needs more time.
- Shadow: users see only the champion; the challenger’s answers are logged for comparison.
- Rollback: the production alias moves back to the previous version; the history stays in the registry.

> **Instructor note.** Keep `solutions/answers.md` (instructor toolkit) out of the participant repository.

# 14. References

- Prometheus downloads and docs — https://prometheus.io/download/ · https://prometheus.io/docs/
- Alertmanager — https://prometheus.io/docs/alerting/latest/alertmanager/
- Grafana OSS download — https://grafana.com/grafana/download
- llama.cpp server metrics (`--metrics`) — https://github.com/ggml-org/llama.cpp/tree/master/tools/server
- Ray Train and Ray Serve — https://docs.ray.io/
- Apache Spark (PySpark) — https://spark.apache.org/docs/latest/api/python/
- Google SRE workbook: alerting on SLOs (burn rates) — https://sre.google/workbook/alerting-on-slos/
- NVIDIA DCGM exporter (production reference only) — https://github.com/NVIDIA/dcgm-exporter

Versions pinned in the kit (checked December 2026): Prometheus 3.13.5 (LTS line), Alertmanager 0.32.0, Grafana 13.x, Ray 2.60.1. Homebrew and winget may install newer versions; the lab works with them.
