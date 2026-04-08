# Agentrail Inspector

> Debug and observe your Agentrail agents visually — timeline, tool calls, orchestration DAG, token usage, and context diffs, all in one place.

A private, self-hosted observability UI for [Agentrail](https://github.com/agentrail/agentrail) applications. The Inspector talks exclusively to the **Inspector API** that your app exposes via `createAgentApp({ inspector: true })`.

> **Distribution model** — The Inspector UI is distributed as a pre-built Docker image. The frontend source code is proprietary and not included in this repository. This repo contains only the Docker Compose reference and documentation.

---

## Features

### Sessions

Browse all agent sessions with user/tenant tags, conversation turn counts, total token usage, and live status at a glance.

![Sessions](assets/sessions.png)

---

### Timeline

Two views of the same trace data. Switch between **list** (drill into any event's full payload) and **graph** (bird's-eye turn flow across all conversation runs).

<table>
<tr>
<td width="50%"><img src="assets/timeline.png" alt="Timeline list view" /></td>
<td width="50%"><img src="assets/timeline-graph.png" alt="Timeline graph view" /></td>
</tr>
</table>

#### Replay

Step through events at your own pace. The replay bar lets you play, pause, scrub, and control speed (1×–10×). The detail panel tracks the currently revealed event automatically.

![Timeline replay](assets/timeline-replay.png)

---

### Tool Calls

All tool invocations in a session, grouped by conversation run, with call ID, duration, status, and full input/output inspection.

![Tool Calls](assets/tool-calls.png)

---

### Orchestration DAG

Visualize multi-agent orchestration as a DAG. Agents are clustered by conversation batch and you can inspect each agent's role, lifecycle, and last job result.

![Orchestration DAG](assets/orch-dag.png)

---

### Token Usage

Session-level token counters — input, output, total, cache read, and cache write — with an input/output ratio bar.

![Token Usage](assets/token-usage.png)

---

### Context Diff

Browse the full LLM message history sent to the model, filterable by role (user / assistant / tool). Inspect thinking blocks, tool calls, and raw payloads inline.

![Context Diff](assets/context-diff.png)

---

## Quick start

### Prerequisites

- Docker and Docker Compose v2
- An Agentrail app running with `inspector` enabled (see below)

### 1 — Enable the Inspector API in your app

```ts
import { createAgentApp } from "@agentrail/app";

const app = createAgentApp({
  dataDir: "./data",
  profiles: [...],
  summarize: ...,
  inspector: true,
});
```

### 2 — Pull and run the Inspector

```bash
docker pull ghcr.io/agentrail/agentrail-inspector:latest

docker run -d \
  -p 8080:80 \
  -e AGENTRAIL_URL=http://host.docker.internal:3000 \
  --name inspector \
  ghcr.io/agentrail/agentrail-inspector:latest
```

Then open [http://localhost:8080](http://localhost:8080).

### 3 — Or use Docker Compose

Copy `docker-compose.yml` from this repository and edit the `AGENTRAIL_URL` to point at your running Agentrail app:

```bash
curl -O https://raw.githubusercontent.com/agentrail/agentrail-inspector/main/docker-compose.yml
# Edit AGENTRAIL_URL and your app image, then:
docker compose up -d
```

---

## Configuration

| Environment variable | Default | Description |
|---|---|---|
| `AGENTRAIL_URL` | _(required)_ | Base URL of the Agentrail app (e.g. `http://localhost:3000`). The Inspector proxies `/__inspector/*` requests to this URL. |

---

## Security

- The Inspector has **no authentication** built in. Deploy it inside a private network or behind an authenticated reverse proxy (nginx `auth_basic`, Cloudflare Access, OAuth2 Proxy, etc.).
- The Inspector API (`/__inspector`) should **not be exposed publicly**. Restrict it at the network or app layer.
- The UI is served over plain HTTP by default. Terminate TLS at your reverse proxy.

---

## Available image tags

| Tag | Description |
|---|---|
| `latest` | Latest stable build from `main` |
| `v<semver>` | Pinned release |
| `sha-<short>` | Commit-pinned build |

All images are published to `ghcr.io/agentrail/agentrail-inspector`.

---

## Inspector API endpoints

The Inspector UI consumes these endpoints, which are part of the open-source `@agentrail/app` package:

| Method | Path | Description |
|---|---|---|
| `GET` | `/__inspector/sessions` | List all sessions |
| `GET` | `/__inspector/sessions/:id/trace` | Merged runtime + orchestration trace |
| `GET` | `/__inspector/sessions/:id/orchestration` | Orchestration state snapshot |
| `GET` | `/__inspector/health` | Liveness check |

---

## License

The Docker Compose file and documentation in this repository are licensed under [Apache 2.0](LICENSE).

The Inspector UI frontend (distributed as the Docker image) is proprietary software. All rights reserved.
