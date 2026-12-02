<div align="center">

# agent-sidecar

**A zero-dependency HTTP proxy that transparently injects experiment & agent identity
into LLM API calls.**

Deployed as a sidecar container next to an AgentCert agent. Agents speak unmodified
OpenAI-compatible JSON to `localhost:4001`; the sidecar adds Langfuse-canonical metadata
(`trace_id`, `trace_name`, `session_id`, `generation_name`, plus agent identity) and
forwards the request to the upstream LiteLLM proxy. **The agent code stays oblivious.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python)
![No-Deps](https://img.shields.io/badge/Dependencies-stdlib%20only-success?style=flat-square)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey?style=flat-square)

</div>

---

## Why a sidecar?

The AgentCert platform needs LLM requests to carry the experiment run ID,
agent ID, workflow name, and a deterministic `trace_id` so that:

- Langfuse can group spans into per-experiment traces.
- The certifier can correlate trace data back to the originating chaos experiment.
- Agents themselves remain **portable** — no AgentCert-specific code, no SDK to
  maintain across language stacks, no rebuilds when metadata fields change.

The sidecar solves this at the network boundary. Agents make standard OpenAI requests to
a localhost port; the sidecar rewrites them in flight.

```
┌──────────────┐  POST :4001         ┌──────────────────┐  POST upstream
│   AI Agent   │ ───── /chat/        │  agent-sidecar   │ ─── /chat/ ──────▶ LiteLLM
│  (any lang)  │       completions   │   (proxy.py)     │     completions    :4000
└──────┬───────┘                     └───────┬──────────┘
       │ standard openai client              │ injects metadata into the JSON body
       │ — knows nothing about               │ (openai-metadata mode)
       │ AgentCert                           │ or as X-Experiment-* headers
       │                                     │ (http-header mode)
       ▼                                     ▼
                                ┌────────────────────────┐
                                │ ConfigMap (auto-read)  │
                                │ /etc/agent/metadata/   │
                                │   NOTIFY_ID            │
                                │   SESSION_ID           │
                                │   WORKFLOW_NAME        │
                                │   WORKFLOW_UID         │
                                │   AGENT_NAME           │
                                │   AGENT_ROLE           │
                                │   AGENT_ID             │
                                │   AGENT_VERSION        │
                                │   CURRENT_FAULT_NAME   │
                                └────────────────────────┘
```

---

## What the proxy actually does

All of the logic lives in [`proxy.py`](proxy.py) — a single file, **Python
stdlib only** (`http.server`, `urllib.request`, `json`, `threading`, `os`).

| Function | What it does |
|---|---|
| `main()` | Boots `HTTPServer` on `0.0.0.0:${SIDECAR_PORT}` |
| `ProxyHandler.do_POST/GET/PUT/DELETE/OPTIONS` | Mirrors every method/header/body to `UPSTREAM_URL` |
| `_load_context()` | Reads the nine context keys from the ConfigMap mount (or env vars) on every request; merges with the previous request's cache when the `notify_id` matches (guards against transient mount reads) |
| `_inject_metadata()` | Parses JSON body, merges context into the top-level `metadata` dict, sets `trace_id` (from `notify_id`), `trace_name` (from `workflow_name`), optional `session_id` and `current_fault_name`, plus agent identity fields; rewrites the request body |
| `_detect_generation_name()` | Regex over message content classifies each call as `"tool-selection"` or `"llm-analysis"` for cleaner Langfuse spans |
| `_remember_trace_id()` | Caches the last `trace_id` so log lines emit a clear *"trace switched"* event when experiments change |
| `_build_context_headers()` | Alternate injection path — emits `X-Experiment-<Key>` HTTP headers instead of touching the body |

ConfigMap key ↔ Langfuse field mapping:

| ConfigMap key | Langfuse field | Notes |
|---|---|---|
| `NOTIFY_ID` | `trace_id` + `metadata.experiment_run_id` + `metadata.notify_id` | Same run ID used for trace grouping and certifier lookup |
| `SESSION_ID` | `metadata.session_id` | Groups runs in one benchmarking session when supplied |
| `WORKFLOW_NAME` | `trace_name` + `metadata.workflow_name` | Argo workflow display name |
| `WORKFLOW_UID` | `metadata.workflow_uid` | Kubernetes workflow UID |
| `AGENT_ID` | `metadata.agent_id` | Registry UUID |
| `AGENT_NAME` | body `metadata.agent_name` | Human-readable name |
| `AGENT_ROLE` | body `metadata.agent_role` | e.g. `flash-agent` / `k8s-agent` |
| `AGENT_VERSION` | body `metadata.agent_version` | Chart/image version |
| `CURRENT_FAULT_NAME` | `metadata.current_fault_name` | Current fault, including an empty value between fault windows when the ConfigMap key exists |

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `SIDECAR_PORT` | `4001` | Port the proxy listens on |
| `UPSTREAM_URL` | `http://localhost:4000` | LiteLLM (or other OpenAI-compatible) URL |
| `INJECTION_MODE` | `openai-metadata` | `openai-metadata` (JSON body), `http-header`, or `none` |
| `CONFIG_MOUNT` | `/etc/agent/metadata` | ConfigMap volume path (each file is one key) |

ConfigMap reads happen on every request — refreshes hot, no restart needed. Kubernetes'
~60 s ConfigMap propagation delay applies.

---

## Build

The image is published as `agentcert/agent-sidecar:latest` from the project's
[`Dockerfile`](Dockerfile) — `python:3.12-slim`, non-root `sidecar:1000`, single
`proxy.py`, port `4001`.

```bash
make build                      # → agentcert/agent-sidecar:latest
make build-no-cache             # full rebuild
make push                       # push IMAGE_TAG (default latest) to the resolved registry
make build-push                 # build + push
make tag NEW_TAG=v1.0.0
make kind-load KIND_CLUSTER_NAME=<cluster>   # kind load docker-image into that cluster
make clean                      # remove local image
make run                        # docker run -p 4001:4001 -e UPSTREAM_URL=... :latest
```

[`build-agent-sidecar.sh`](build-agent-sidecar.sh) builds only this image through the
monorepo's `scripts/build-and-push.sh`: locally by default, `--push` publishes it,
`--kind-load` loads it into KinD. Release tags come from
`scripts/build-and-push.sh --push --tag RELEASE-N`, not from `make push`.

---

## Local development

```bash
# Run against an external LiteLLM
docker run --rm -p 4001:4001 \
  -e UPSTREAM_URL=http://host.docker.internal:4000 \
  -e INJECTION_MODE=openai-metadata \
  agentcert/agent-sidecar:latest

# Smoke test (assumes LiteLLM up on :4000 with model gpt-4o)
curl -s -X POST http://localhost:4001/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
        "model": "gpt-4o",
        "messages": [{"role":"user","content":"hello"}]
      }' | jq .
```

Inject mock context:

```bash
docker run --rm -p 4001:4001 \
  -e UPSTREAM_URL=http://host.docker.internal:4000 \
  -e CONFIG_MOUNT=/tmp/ctx \
  -v $(pwd)/example-ctx:/tmp/ctx:ro \
  agentcert/agent-sidecar:latest
```

Where `example-ctx/` is a directory of single-line files named `NOTIFY_ID`,
`WORKFLOW_NAME`, … (one key per file — mirrors how a Kubernetes ConfigMap volume
mounts).

---

## Kubernetes integration

The sidecar is auto-injected by [`agent-charts/charts/flash-agent`](../agent-charts/charts/flash-agent)
when `sidecar.enabled=true` in the chart's values. The chart wires the ConfigMap mount,
sets `SIDECAR_PORT`, and uses `sidecar.upstream` for `UPSTREAM_URL`. Its default
points to the ACE platform LiteLLM service at
`http://litellm.ace.svc.cluster.local:14000`. If you deploy the standalone
LiteLLM manifests, set `sidecar.upstream` to
`http://litellm-proxy.litellm.svc.cluster.local:4000` instead.

```yaml
# values.yaml fragment
sidecar:
  enabled: true
  port:     4001
  upstream: http://litellm.ace.svc.cluster.local:14000
  injectionMode: openai-metadata
  image:
    registry: docker.io
    repository: agentcert/agent-sidecar
    tag: latest
    pullPolicy: IfNotPresent
```

The `flash-agent` chart automatically sets the agent's `OPENAI_BASE_URL` to
`http://localhost:4001/v1` while the sidecar is enabled. Other agent charts must
wire their LLM client to the sidecar port themselves.

---

## Security considerations

The sidecar was documented in the flash-agent data-leakage analysis
(`AgentCert/docs/Flash-agent-data-leakage-analysis.md`, since removed from AgentCert in
commit `9e5479f`) as the source of risk **RC-4**: it stamps experiment identity onto every outgoing LLM
call, which lets a Langfuse-aware agent in theory correlate itself to the experiment
context. The documented mitigation is server-side blind-observer integrity checks rather
than disabling the sidecar — the metadata is the whole point.

---

## Relationship with the rest of the stack

| Component | Relationship |
|---|---|
| [`agent-charts`](../agent-charts) | Helm-injects this container alongside the agent pod and wires the ConfigMap |
| [`AgentCert`](../AgentCert) | Writes the ConfigMap content (`NOTIFY_ID`, `WORKFLOW_*`, `AGENT_*`) when a scenario starts |
| [`agentcert-stack`](../agentcert-stack) | Provides the LiteLLM proxy this sidecar forwards to |
| [`certifier`](../certifier) | Consumes the resulting Langfuse traces — the injected `trace_id` is the join key |

---

## License

Apache 2.0 — see [LICENSE](LICENSE).
