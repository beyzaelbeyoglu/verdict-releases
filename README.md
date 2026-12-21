# Verdict

**Verdict tells you whether a release got slower.** It reads the result of a k6 or JMeter load test, compares it with a saved **baseline** (the last good run), and gives one answer: **PASS**, **WARN** or **FAIL**. It also writes a report you can open, commit and use as a CI gate.

- Works with **k6** and **JMeter**
- One command, no server, no database: everything is files in your repo
- HTML/Markdown reports, a PR comment for CI, and a **trend** across releases
- Optional: Kubernetes server-side metrics from **Grafana**, an **AI summary**, and use from **Copilot chat**

Latest version: **0.3.3** · [Releases](https://github.com/beyzaelbeyoglu/verdict-releases/releases)

---

## Contents

1. [Install](#1-install)
2. [Quick start (5 minutes)](#2-quick-start-5-minutes)
3. [How the verdict is decided](#3-how-the-verdict-is-decided)
4. [Feature tour](#4-feature-tour)
   [doctor](#41-doctor--check-the-setup) ·
   [analyze](#42-analyze--the-core) ·
   [reports](#43-reports) ·
   [baselines](#44-baselines) ·
   [profiles](#45-profiles--one-baseline-per-test-scenario) ·
   [experiments](#46-experiments--try-something-without-touching-history) ·
   [config](#47-config--tune-the-rules) ·
   [trend](#48-trend--the-slow-creep) ·
   [server metrics](#49-server-side-metrics-kubernetes--grafana) ·
   [AI summary](#410-ai-summary) ·
   [CI and PR comments](#411-ci-and-pr-comments) ·
   [JMeter](#412-jmeter) ·
   [Copilot chat (MCP)](#413-copilot-chat-mcp)
5. [What to commit](#5-what-to-commit)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. Install

### macOS (Homebrew)

```bash
brew install beyzaelbeyoglu/tap/verdict
verdict --version
```

This installs Java 21 automatically if needed. Upgrade later with `brew upgrade verdict`.

### Linux, Windows or CI (no Homebrew)

You need **Java 21+**. Download the jar from the [latest release](https://github.com/beyzaelbeyoglu/verdict-releases/releases/latest) and run it with `java -jar`:

```bash
curl -fsSL -o verdict.jar \
  https://github.com/beyzaelbeyoglu/verdict-releases/releases/download/v0.3.3/verdict-0.3.3.jar
java -jar verdict.jar --version
```

To type just `verdict`, create a small launcher on your PATH:

```bash
sudo tee /usr/local/bin/verdict > /dev/null <<'SH'
#!/usr/bin/env bash
exec java -jar /path/to/verdict.jar "$@"
SH
sudo chmod +x /usr/local/bin/verdict
```

### Also useful

- **k6** (`brew install k6`) or **JMeter** to produce the results
- **GitHub Copilot CLI**, only if you want the AI summary or Copilot chat

---

## 2. Quick start (5 minutes)

Run these from the root of your project (the repo that holds your load test).

**1. Create a workspace.** Run this once per project; it creates a `.verdict/` folder.

```bash
verdict init --tool k6 --profile checkout
```

- `checkout` is the name of your test scenario. Use any name.

**2. Run your load test and save the results as JSON.**

```bash
k6 run --out json=results/run1.json your-test.js
```

**3. Make that first run the baseline.** This is the reference every later run is compared with.

```bash
verdict baseline promote --input results/run1.json --label 1.0.0 --reason "initial baseline"
```

**4. Change something (a new release), run the test again and compare:**

```bash
k6 run --out json=results/run2.json your-test.js
verdict analyze --input results/run2.json --label 1.0.1
```

You get `Verdict: PASS`, `WARN` or `FAIL`, and three report files:

```
.verdict/reports/checkout/<date>-1.0.1.json    the full result (commit it)
.verdict/reports/checkout/<date>-1.0.1.md      readable summary (commit it)
.verdict/artifacts/checkout/<date>-1.0.1.html  interactive dashboard (don't commit)
```

**5. Open the HTML report:**

```bash
open .verdict/artifacts/checkout/*-1.0.1.html      # macOS; use xdg-open on Linux
```

That's the whole loop: **run → analyze → read the report**, and promote a new baseline when you accept a new level of performance.

> Every command finds `.verdict/` by looking in the current folder and its parents (like git). File paths you pass, such as `--input`, are relative to where you are.

---

## 3. How the verdict is decided

For **each endpoint**, the run is compared with the baseline:

| Metric | WARN when | FAIL when |
|---|---|---|
| p95 latency | +10% | +20% |
| p99 latency | +15% | +30% |
| Error rate | +10% relative **or** +1 percentage point | +25% relative **or** +3 points |
| Throughput | −5% | −10% |
| Request count | −10% | −25% |

These are the defaults that `verdict init` writes. All of them can be changed ([config](#47-config--tune-the-rules)).

- **Noise guard.** A latency percentage only counts if the absolute increase is at least `minLatencyP95DeltaMsForRatio` (default 10 ms; p99 has its own). So 5 ms → 8 ms (+60%) can't fail a build. Raise it for noisy environments, e.g. 50.
- **Only p95 and p99 gate.** p50, p90, average, min and max are shown for context but never cause WARN/FAIL.
- **New and removed endpoints.** An endpoint that isn't in the baseline passes and is shown. An endpoint that is in the baseline but missing from the run gives a WARN.
- **The worst endpoint decides** the overall verdict.

**Exit codes:**

| Code | Meaning |
|---|---|
| `0` | PASS or WARN |
| `1` | FAIL (or WARN with `--warn-as-error`) |
| `2` | Usage error (e.g. an unknown option) |
| `3` | Input or internal error (e.g. file not found) |

---

## 4. Feature tour

Each section is copy-paste ready. The examples use the profile `checkout`; replace it with yours.

### 4.1 `doctor` — check the setup

```bash
verdict doctor
verdict doctor -p checkout
```

Checks the workspace, the config, k6/JMeter, the baseline, the Grafana connection (if configured) and the AI CLI. Every problem comes with the command that fixes it. It exits `1` if something is broken, so you can use it as a CI pre-flight step.

### 4.2 `analyze` — the core

```bash
verdict analyze --input results/run2.json --label 1.0.1
```

Useful options:

| Option | Does |
|---|---|
| `--label 1.0.1` | Names the run (use the release version; it shows up in the trend) |
| `-p checkout` | Which profile (test scenario) to use |
| `--experiment` | Save to `experiments/` instead: never in the trend ([4.6](#46-experiments--try-something-without-touching-history)) |
| `--no-save` | Just print the verdict, write nothing |
| `--warn-as-error` | Treat WARN as a failure (exit 1) |
| `--report-html file.html` / `--report-md file.md` | Also write the report to a specific path |
| `--pr-comment pr.md` | Write a short comment for a pull request ([4.11](#411-ci-and-pr-comments)) |
| `--no-prometheus` / `--no-llm` | Skip server metrics / the AI summary for this run |

To see only the exit code:

```bash
verdict analyze --input results/run2.json --no-save > /dev/null ; echo "exit=$?"
```

### 4.3 Reports

Each `analyze` writes:

- **`.json`**: everything, including the per-minute timeline. It's the source for the trend and for re-rendering.
- **`.md`**: verdict, key metrics and the failing checks. It reads nicely on GitHub.
- **`.html`**: a self-contained dashboard with the verdict overview, threshold gauges, a searchable endpoint table, an interactive timeline (zoom, per endpoint) and light/dark themes. It works offline.

The HTML is not committed (it's big and changes on every render). Re-create it any time from a committed `.json`:

```bash
ls .verdict/reports/checkout/
verdict report render --report .verdict/reports/checkout/*-1.0.1.json --out out/1.0.1.html
open out/1.0.1.html
```

### 4.4 Baselines

```bash
verdict baseline show                 # what this profile is compared with
verdict baseline list                 # every profile's baseline
verdict baseline history              # who promoted what, when and why
verdict baseline promote --input results/run5.json --label 1.2.0 --reason "new caching layer, accepted"
```

- Promote when you **accept** a new performance level, e.g. a deliberate trade-off or a faster release.
- `--reason` is recorded in the history.
- The replaced baseline is kept in `baselines/archive/`, so nothing is lost.
- Commit `.verdict/baselines/` so the whole team compares with the same reference.

### 4.5 Profiles — one baseline per test scenario

A **profile** is a named test scenario with its own baseline, reports and trend. Use one per load shape or environment. Comparing 50 req/min with 300 req/min, or staging with production, is meaningless.

```bash
verdict baseline promote -p nightly --input results/nightly-1.json --reason "first nightly run"
verdict analyze -p nightly --input results/nightly-2.json --label 2026-01-15
verdict baseline list
```

- Choose the profile with `-p` / `--profile`, or `export VERDICT_PROFILE=nightly`.
- Without either, the default from `verdict init` is used.
- Each profile gets its own folders: `baselines/<profile>.json`, `reports/<profile>/`, and so on.

### 4.6 Experiments — try something without touching history

```bash
verdict analyze --input results/try-cache-off.json --label try-cache-off --experiment
```

- It is still compared with the baseline and still gets a full report.
- It is saved under `.verdict/experiments/<profile>/` (git-ignored).
- It **never** appears in the trend.

Use it for "what if" runs: a different config, a bigger load, a debugging session.

### 4.7 `config` — tune the rules

The rules live in `.verdict/verdict.json`. You can edit the file, or:

```bash
verdict config get                                          # print the whole config
verdict config get | jq .thresholds.global                  # just the global rules (needs jq)
verdict config set thresholds.global.maxLatencyP95FailRegression=0.3
verdict config set thresholds.global.minLatencyP95DeltaMsForRatio=50
```

**Different rules for one endpoint.** Put the whole key in one pair of double quotes:

```bash
verdict config set "thresholds.endpoints.POST /checkout.maxLatencyP95FailRegression=0.4"
```

- The endpoint name is exactly as it appears in the report: method + path.
- Ratios are fractions: `0.2` = 20%. Throughput and count limits are negative (`-0.1` = 10% drop).
- WARN doesn't fail a pipeline unless you add `--warn-as-error`.

### 4.8 `trend` — the slow creep

`analyze` compares two runs. If every release is 8% slower and WARN starts at 10%, every release passes while the service gets 40% slower over five releases. `trend` shows that. It reads every saved report of the profile.

```bash
verdict trend                                        # table + sparklines in the terminal
verdict trend --last 10                              # only the last 10 runs
verdict trend --endpoint "POST /checkout"            # one endpoint
verdict trend --report-html out/trend.html && open out/trend.html
verdict trend --endpoint "POST /checkout" --report-html out/trend-checkout.html
verdict trend --report-md out/trend.md
```

The HTML trend shows:
- p95 first → latest, and how often the baseline moved
- p95 and throughput charts, one point per release, colored by verdict
- the baseline as a dashed line

Experiments are never included. `trend` never fails a build.

### 4.9 Server-side metrics (Kubernetes + Grafana)

Latency tells you *that* something got slower. Server metrics tell you *where*. There are three modes:

| Mode | Setup | What you get |
|---|---|---|
| **Off** (default) | nothing | latency, errors and throughput only |
| **Scenario** (recommended on Kubernetes) | paste one Grafana link | which services the test hit, each checked against its own CPU/memory limits |
| **Custom Prometheus queries** | write PromQL in `verdict.json` | any metric you choose (DB pool, queue length, GC...) with your own limits |

**Scenario mode:**

```bash
export GRAFANA_TOKEN=...            # Grafana service-account token, Viewer role
verdict scenario set --from "https://grafana.example.com/d/abc/kubernetes-compute-resources-workload?var-namespace=shop&var-workload=checkout" --token-env GRAFANA_TOKEN
verdict scenario show
verdict doctor
```

- Use a link to any Grafana dashboard that has `var-namespace` in its URL; the *Kubernetes / Compute Resources / Workload* dashboard is ideal.
- The workload in the link is **pinned**.
- Only the **name** of the token variable is saved, never the token.

On every `analyze`:
- **Discovery.** Each workload's CPU and network in the 10 minutes before the test is compared with the test window. Workloads that clearly rose are "involved".
- **Checks against each pod's own limits:** memory WARN > 80% / FAIL > 90%, CPU WARN > 80%, throttling WARN > 25%, any restart FAIL (OOM kills are named).
- **Gating.** Only **pinned** services can change the verdict. Everything else is shown as *info*, so other traffic in a shared cluster can't fail your build.
- The report has a **Services involved** table with limit bars and a Grafana link per service.

```bash
verdict scenario set --add-pin payments          # also gate on 'payments'
verdict scenario set --unpin payments
```

Requirements:
- Grafana with a Prometheus datasource
- kube-state-metrics, cAdvisor and the recording rule `namespace_workload_pod:kube_pod_owner:relabel` (all standard in kube-prometheus-stack)

Nothing is installed in the cluster; queries go through Grafana. `verdict doctor` tells you exactly what is missing.

The metrics must still exist in Prometheus when you analyze, so analyze soon after the run.

**Custom queries:** in `.verdict/verdict.json`:

```json
"prometheus": {
  "enabled": true,
  "baseUrl": "http://localhost:9090",
  "auth": { "type": "none" },
  "queries": {
    "cpu":    "max(process_cpu_usage{job=\"checkout\"})",
    "dbPool": "max(hikaricp_connections_active{application=\"checkout\"})"
  },
  "resourceThresholds": {
    "cpu":    { "warnAbove": 0.8, "failAbove": 0.95, "gateOn": "AVERAGE" },
    "dbPool": { "warnAbove": 40 }
  }
}
```

- Each query runs over the test window.
- Limits are in whatever unit your query returns.
- `warnGrowthRatio` / `failGrowthRatio` catch growth from the start to the end of the run, e.g. a memory leak.
- A query without thresholds is shown but never gates.
- For auth, use `"auth": {"type": "bearer", "tokenEnv": "PROM_TOKEN"}`, or `"basic"` with `usernameEnv` / `passwordEnv`.
- If a `grafana` block is configured (scenario mode), custom queries go through Grafana too, so both modes can run together.

**Fail-soft:** if Grafana or Prometheus is unreachable, the report says so and the latency verdict is unchanged.

### 4.10 AI summary

Verdict can add a short written analysis to each report ("what changed, where to look first"). It uses the **GitHub Copilot CLI** you're already logged into, so no API key is needed.

```bash
verdict config set llm.enabled=true
verdict config set llm.model=claude-sonnet-5          # any model your Copilot CLI offers
verdict analyze --input results/run2.json --label 1.0.1
```

- Only aggregated numbers are sent: the verdict, per-endpoint baseline vs current, failed checks and the services summary. No requests, payloads or tokens.
- The AI **never changes the verdict**. If it's slow or unavailable, the report is just written without it.
- Each run uses Copilot credits. Skip it for one run with `--no-llm`.

You can also write the analysis yourself:

```bash
verdict attach-analysis --report .verdict/reports/checkout/<file>.json \
  --summary "p95 up 40% on POST /checkout" --finding "new DB query per cart item" --finding "fixed in 1.0.2"
```

### 4.11 CI and PR comments

`analyze` exits `1` on FAIL, so any CI system can gate on it. For pull requests, `--pr-comment` writes a short, stable Markdown comment:

```bash
verdict analyze --input results/run.json --label "$VERSION" --no-save \
  --report-html out/report.html --pr-comment out/comment.md \
  --report-link "https://link-to-your-ci-run"
```

```
**❌ FAIL** — 7 failing checks across 2 endpoints.

Affected: `POST /checkout`, `GET /cart`

Full report: https://link-to-your-ci-run
```

**GitHub Actions example.** It checks a result committed in a PR, comments the verdict and blocks the merge on FAIL:

```yaml
name: Perf gate
on:
  pull_request:
    paths: ['results/**', '.verdict/**']
permissions:
  contents: read
  pull-requests: write
jobs:
  verdict:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '21' }
      - name: Install Verdict
        run: |
          curl -fsSL -o /tmp/verdict.jar \
            https://github.com/beyzaelbeyoglu/verdict-releases/releases/download/v0.3.3/verdict-0.3.3.jar
          printf '#!/usr/bin/env bash\nexec java -jar /tmp/verdict.jar "$@"\n' | sudo tee /usr/local/bin/verdict > /dev/null
          sudo chmod +x /usr/local/bin/verdict
      - name: Analyze
        id: gate
        run: |
          mkdir -p out
          set +e
          verdict analyze -p checkout --input results/checkout/latest.json --label "${{ github.head_ref }}" \
            --no-save --no-llm --no-prometheus \
            --report-html out/report.html --pr-comment out/comment.md \
            --report-link "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" > /dev/null
          echo "code=$?" >> "$GITHUB_OUTPUT"
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: verdict-report, path: out/ }
      - name: Comment on the PR
        if: always()
        env: { GH_TOKEN: "${{ github.token }}" }
        run: gh pr comment ${{ github.event.pull_request.number }} --body-file out/comment.md
      - name: Gate
        run: exit ${{ steps.gate.outputs.code }}
```

Adjust the `--input` path to wherever your pipeline puts the result.

- After merge, a second job can run `analyze` **without** `--no-save` and commit `.verdict/reports/`. Your git history then becomes the performance history, and `trend` works for everyone.
- To make the gate block merges, mark the check as **required** in the branch protection rules.

Outside a workspace (no `.verdict/`), pass the files directly:

```bash
verdict analyze --tool k6 --input run.json --baseline baseline.json --config verdict-config.json
```

### 4.12 JMeter

Save results as CSV with a header row:

```bash
jmeter -n -t plan.jmx -l results/run1.csv \
  -Jjmeter.save.saveservice.output_format=csv -Jjmeter.save.saveservice.print_field_names=true
```

```bash
verdict init --tool jmeter --profile checkout        # or pass --tool jmeter on each command
verdict baseline promote --input results/run1.csv --reason "initial baseline"
verdict analyze --input results/run2.csv --label 1.0.1
```

- The required columns are `timeStamp`, `elapsed`, `label` and `success`.
- Don't export transaction-controller parent samples; they double-count requests.
- JMeter labels are free text. Map them to endpoint names with `aliases` in `verdict.json`, e.g. `"aliases": { "Get Cart": "GET /cart" }`. Then k6 and JMeter results of the same API line up.

### 4.13 Copilot chat (MCP)

Verdict has a built-in MCP server, so Copilot can use Verdict for you. You ask in plain language and Copilot runs the real commands:

- "Run doctor and tell me if anything is missing"
- "Analyze results/run2.json with label 1.0.1 and explain the result"
- "Why did the last run fail?"
- "Generate a trend HTML report for POST /checkout and open it"
- "Show the baseline history"
- "Run tests/checkout.js against http://localhost:8080 and compare it to the baseline"
- "Promote the last run as the new baseline"

You don't start the server yourself: Copilot starts `verdict mcp` in the background when it needs it.

#### Before you start

1. Verdict is installed and `verdict --version` works in a terminal ([Install](#1-install)).
2. Your project has a workspace (`verdict init`) and, ideally, a baseline ([Quick start](#2-quick-start-5-minutes)).
3. You have Copilot: the **Copilot CLI** (`copilot`) or **VS Code** with GitHub Copilot Chat.

#### Option A: Copilot CLI

**1. Register the server.** Do this once per machine:

```bash
copilot mcp add verdict -- verdict mcp
copilot mcp get verdict          # shows: Command: verdict mcp
```

**2. Start Copilot from your project folder**, the one that contains `.verdict/`:

```bash
cd ~/projects/checkout-service
export GRAFANA_TOKEN=...         # only if you use Grafana scenario mode
copilot
```

**3. Check it's connected.** Inside Copilot, type:

```
/mcp list
```

`verdict` should show as **connected**. `/mcp get verdict` lists its 17 tools.

**4. Ask a question:** "Run verdict doctor and summarize the result."

Notes:
- Verdict works on the project in the folder where Copilot was started. To always use one project, register it with a fixed workspace instead:
  `copilot mcp add verdict -- verdict mcp --workspace /full/path/to/project`
- The server inherits your terminal's environment, so `GRAFANA_TOKEN` must be exported **before** you start `copilot`. Don't put the token in the MCP config file.
- After changing the config, run `/mcp reload` or restart Copilot.

#### Option B: VS Code

**1.** Create `.vscode/mcp.json` in the project. You can commit it so the whole team gets it:

```json
{
  "servers": {
    "verdict": {
      "type": "stdio",
      "command": "verdict",
      "args": ["mcp"],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

**2.** VS Code shows a **Start** button above the `verdict` entry in that file. Click it, or open the Command Palette and run **MCP: List Servers** → `verdict` → **Start**.

**3.** Open Copilot Chat in **Agent** mode. Click the tools icon and check that the Verdict tools are listed and ticked.

**4.** Ask: "Run verdict doctor and summarize the result."

Notes:
- If VS Code says it can't find `verdict`, it was probably opened from the Dock and doesn't see your shell's PATH. Use the full path in `"command"`: `/opt/homebrew/bin/verdict` (Apple Silicon) or `/usr/local/bin/verdict` (Intel). Run `which verdict` to see yours.
- For Grafana, add `"env": { "GRAFANA_TOKEN": "${input:grafanaToken}" }` and an `"inputs"` entry so VS Code asks for the token instead of saving it in the file. Or start VS Code from a terminal where it's exported: `code .`.

#### Running load tests from chat

`run_load_test` starts k6 (`.js`) or JMeter (`.jmx`) for you, and it is locked down:

- **Only allowed hosts.** The target URL and every host written in the script must be in `mcp.allowedTargets`. The default is `localhost` and `127.0.0.1`. To allow another host:
  ```bash
  verdict config set 'mcp.allowedTargets=["localhost","staging.example.com"]'
  ```
  Entries can be `host`, `host:port` or `*.domain`. Copilot can't add hosts on its own; it asks you.
- **The target is passed to your script** as `TARGET`: use `__ENV.TARGET` in k6 or `${__P(target)}` in JMeter.
- One test runs at a time. A test still running when Copilot disconnects is stopped.
- Results go to `.verdict/artifacts/<profile>/runs/`, then Copilot analyzes them.
- If k6/JMeter isn't found, set `VERDICT_K6_BIN` / `VERDICT_JMETER_BIN` to its full path in the server's `env`.

#### What Copilot can do (the 17 tools)

| Tool | Same as |
|---|---|
| `init`, `doctor` | `verdict init`, `verdict doctor` |
| `analyze` | `verdict analyze`; Copilot then writes the AI summary itself and saves it with `attach_analysis` |
| `report_render` | `verdict report render` (returns the HTML path to open) |
| `trend` | `verdict trend` |
| `baseline_show` / `baseline_list` / `baseline_history` | `verdict baseline show` / `list` / `history` |
| `baseline_promote` | `verdict baseline promote`; **always asks you to confirm** |
| `config_get` / `config_set` | `verdict config get` / `set` |
| `scenario_set` / `scenario_show` | `verdict scenario set` / `show` |
| `run_load_test` / `get_run_status` / `cancel_run` | start / watch / stop a k6 or JMeter run |

#### If it doesn't work

| Problem | Fix |
|---|---|
| `verdict` shows **failed** in `/mcp list` | Run `verdict --version` in a terminal. If that fails, fix the install first. In VS Code, use the full path to `verdict`. |
| "No .verdict workspace found" | Copilot was started outside your project. `cd` into it and restart Copilot, or register with `--workspace /path`. |
| Copilot answers without using Verdict | Say it explicitly: "Use the verdict tools to ...". In VS Code, check that Agent mode is on and the tools are ticked. |
| Old results / an old HTML report | Ask it to regenerate: "Generate a new trend HTML report and open it." |
| Load test refused | The host isn't in `mcp.allowedTargets` (see above). |
| Grafana metrics missing in chat runs | The token wasn't in the environment when the server started. Export it, then `/mcp reload`. |

---

## 5. What to commit

```
.verdict/
  workspace.json              default tool + profile          commit
  verdict.json                rules, Grafana, AI settings     commit (never contains tokens)
  baselines/                  baselines, history, archive     commit
  reports/<profile>/          .json + .md per analyze         commit (trend reads these)
  experiments/                --experiment runs               ignored
  artifacts/                  HTML reports                    ignored (verdict report render)
```

`verdict init` writes the `.gitignore` for you. Raw k6/JMeter output can be large: commit it compressed (`.json.gz`) or keep it as a CI artifact.

---

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `could not read k6 input: ...` (exit 3) | The `--input` path is relative to your **current folder**, not to `.verdict/`. Check with `ls`. |
| `zsh: no matches found: .verdict/reports/...` | You're not in the project root, or the label doesn't exist. Run `ls .verdict/reports/<profile>/`. |
| `Unmatched argument` | A space inside a value. Put it in quotes: `--endpoint "POST /checkout"`. |
| Verdict says `NO_BASELINE` (exit 0) | This profile has no baseline yet. Promote one first: `verdict baseline promote --input results/run1.json --reason "initial baseline"`. |
| Resource metrics: `Response has no 'status' field` | The Grafana token is wrong or expired. Export the real value (`export GRAFANA_TOKEN=...`) and run `verdict doctor`. |
| Resource metrics: `No pods found` | Prometheus no longer has data for that time window (e.g. retention, or a restart without persistent storage). Analyze soon after the run. |
| Pasted commands fail on `#` comments in zsh | Run `setopt interactivecomments` (add it to `~/.zshrc`). |
| Not sure what's wrong | `verdict doctor` |

`verdict --help` lists all commands. Subcommands don't have a `--help` flag yet: `verdict analyze -h` prints "Unknown option" followed by the full list of that command's options.
