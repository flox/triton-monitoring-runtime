# triton-monitoring

Prometheus + Grafana observability stack for a remote [NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server). Designed for workshop attendees to `flox pull` and run on their laptops (macOS or Linux), monitoring a shared Triton instance over Tailscale.

## Usage

```bash
# Pull from FloxHub and activate with services
flox pull barstoolbluz/triton-monitoring
cd triton-monitoring
flox activate -s

# Monitor a different Triton instance
TRITON_HOST=my-server.ts.net flox activate -s

# Reset all cached configs and data (clean slate)
RESET=1 flox activate -s
```

Then open:

- **Grafana**: http://localhost:3000 (anonymous access enabled)
- **Prometheus**: http://localhost:9090

## Platform support

The `flox/triton-flox-monitoring` package is constrained to:

- `x86_64-linux`
- `aarch64-darwin` (Apple Silicon)

Intel Mac (`x86_64-darwin`) and ARM Linux (`aarch64-linux`) are not supported.

## Environment variables

Override any variable at activation time: `VAR=value flox activate -s`

| Variable | Default | Description |
|----------|---------|-------------|
| `TRITON_HOST` | `steve-ethos.penguin-logarithm.ts.net` | Remote Triton server hostname (Tailscale) |
| `TRITON_METRICS_PORT` | `8002` | Triton Prometheus metrics port |
| `RESET` | `0` | Set to `1` to wipe cached configs/data and regenerate from scratch |
| `PROMETHEUS_HOST` | `0.0.0.0` | Prometheus listen address |
| `PROMETHEUS_PORT` | `9090` | Prometheus listen port |
| `GF_SERVER_HTTP_ADDR` | `0.0.0.0` | Grafana listen address |
| `GF_SERVER_HTTP_PORT` | `3000` | Grafana listen port |
| `GF_SECURITY_ADMIN_PASSWORD` | `admin` | Grafana admin password |

## Dashboard

10-panel dashboard with a `model` template variable for filtering.

| Panel | Type | Metric(s) |
|-------|------|-----------|
| Inference Throughput | timeseries | `rate(nv_inference_count)` |
| Request Success / Failure Rate | timeseries | `nv_inference_request_success`, `nv_inference_request_failure` |
| Average Request Latency | timeseries | `nv_inference_request_duration_us` / request count |
| Average Queue Time | timeseries | `nv_inference_queue_duration_us` / request count |
| Compute Time Breakdown | timeseries | `nv_inference_compute_{input,infer,output}_duration_us` (stacked) |
| Pending Requests | timeseries | `nv_inference_pending_request_count` |
| GPU Utilization | timeseries | `nv_gpu_utilization` (per GPU) |
| GPU Memory Usage | timeseries | `nv_gpu_memory_used_bytes` / `nv_gpu_memory_total_bytes` |
| GPU Power | timeseries | `nv_gpu_power_usage` vs `nv_gpu_power_limit` |
| Cumulative Inference Executions | timeseries | `nv_inference_exec_count` |

> **Note**: The 3 GPU panels (Utilization, Memory, Power) require [NVIDIA DCGM](https://developer.nvidia.com/dcgm) running on the Triton host. DCGM is not available on consumer GPUs (GeForce series) -- those panels will show "No data."

## How it works

This environment installs `prometheus`, `grafana`, `curl`, `jq`, and the [`flox/triton-flox-monitoring`](https://github.com/barstoolbluz/build-triton-flox-monitoring) package. On activation, the inline `on-activate` hook:

1. Exports runtime-configurable defaults for all environment variables
2. Creates directory structure for Grafana and Prometheus data
3. Seeds `grafana.ini`, datasource provisioning, dashboard provider, and a 10-panel `triton.json` dashboard
4. Generates `prometheus.yml` targeting `$TRITON_HOST:$TRITON_METRICS_PORT`
5. Prints a summary banner with service URLs

Services (`prometheus`, `grafana`) are started via `flox activate -s` or `flox services start`.

Unlike vllm-monitoring and llamacpp-monitoring (which use packaged init/service scripts), triton-monitoring uses a self-contained inline hook in the manifest. All Grafana configs and the dashboard JSON are generated directly by the hook.

## Architecture

```
Attendee Laptop (macOS/Linux)              Remote Triton Host (Tailscale)
┌──────────────────────┐                  ┌────────────────────────┐
│                      │                  │  Triton Inference Svr  │
│  Prometheus          │   Tailscale net  │  :8002 (/metrics)      │
│  (scrapes metrics)   │ ──────────────→  │                        │
│  localhost:9090      │                  └────────────────────────┘
│                      │
│  Grafana             │
│  (10-panel dashboard)│
│  localhost:3000      │
└──────────────────────┘
```

## Service endpoints

| Service | URL | Description |
|---------|-----|-------------|
| Prometheus | http://localhost:9090 | Metrics query UI |
| Grafana | http://localhost:3000 | Dashboard UI (anonymous access, no login) |
| Triton Metrics | http://\<TRITON_HOST\>:8002 | Remote Prometheus metrics (Tailscale) |

## Authentication

- **Grafana**: Anonymous access is enabled with `Viewer` role -- no login required. Admin login is `admin` / `admin` (set via `GF_SECURITY_ADMIN_PASSWORD`).

## Manifest

```toml
version = 1

[install]
prometheus.pkg-path = "prometheus"
grafana.pkg-path = "grafana"
curl.pkg-path = "curl"
jq.pkg-path = "jq"
triton-monitoring.pkg-path = "flox/triton-flox-monitoring"
triton-monitoring.systems = ["x86_64-linux", "aarch64-darwin"]

[hook]
on-activate = '''
  # Runtime defaults (override at activation: VAR=value flox activate -s)
  export TRITON_HOST="${TRITON_HOST:-steve-ethos.penguin-logarithm.ts.net}"
  export TRITON_METRICS_PORT="${TRITON_METRICS_PORT:-8002}"
  # ... (generates Grafana config, Prometheus config, prints banner)
'''

[services]
prometheus.command = "exec prometheus --config.file=... --storage.tsdb.path=..."
grafana.command = "exec grafana server --homepath=... --config=..."
```

See `.flox/env/manifest.toml` for the full hook.

## File layout

```
triton-monitoring/
  .flox/env/manifest.toml      # Flox manifest (packages, hook, services)
  README.md                     # This file
  FLOX.md                       # Flox environment creation guide
  TESTING-REPORT.md             # End-to-end testing report
  .gitignore

  # Generated at activation in $FLOX_ENV_CACHE:
  $FLOX_ENV_CACHE/
    prometheus.yml              # Prometheus scrape config
    grafana/
      grafana.ini               # Grafana server configuration
      provisioning/
        datasources/
          prometheus.yaml       # Prometheus datasource
        dashboards/
          dashboard.yaml        # File-based dashboard provider
      dashboards/
        triton.json             # 10-panel Triton dashboard
      data/                     # Grafana runtime data
      plugins/                  # Grafana plugins
    prometheus/data/            # Prometheus TSDB data
```

## Troubleshooting

```bash
# Check Prometheus targets
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {scrapeUrl, health}'

# Check Triton metrics directly
curl -s http://$TRITON_HOST:$TRITON_METRICS_PORT/metrics | head -20

# View service logs
flox services logs prometheus
flox services logs grafana

# Restart services after config change
flox services restart
```

> **Note**: The troubleshooting commands above use `curl` and `jq`, both included in this environment. If you don't need them, comment out their lines in `manifest.toml`.
