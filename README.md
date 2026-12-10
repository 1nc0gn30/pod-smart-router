<p align="center">
  <img src="assets/hero-banner.svg" alt="POD Smart Router: print-on-demand order routing engine across Printify and Gelato" width="100%" />
</p>

<h1 align="center">POD Smart Router</h1>

<p align="center">Order routing engine that sends each print-on-demand order to Printify or Gelato based on landed cost, delivery days, and customs.</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License: MIT" />
  <img src="https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square" alt="Python 3.10 or newer" />
  <img src="https://img.shields.io/badge/version-2.5.0-informational?style=flat-square" alt="Version 2.5.0" />
  <img src="https://img.shields.io/badge/deps-zero-lightgrey?style=flat-square" alt="Zero runtime dependencies" />
</p>

| Catalog | Destinations | Rules | Port |
| --- | --- | --- | --- |
| 10 products | 13 country codes | 5 routing rules | `8117` |

## 30-Second Quickstart

```bash
git clone https://github.com/1nc0gn30/pod-smart-router.git
cd pod-smart-router
pip install -e .
./bin/pod-smart-router route --sku gildan_18000 --country GB --rule balanced
./bin/pod-smart-router server --port 8117
```

Open `http://127.0.0.1:8117` in a browser for the workstation.

## What It Does

- **Multi-partner routing**: Compares wholesale pricing, regional hubs, shipping lead times, and customs borders across Printify and Gelato, then selects one supplier per order.
- **Rule-based decision policies**:
  - `balanced`: Weights landed cost, shipping days, and customs avoidance.
  - `cheapest`: Selects the lowest landed wholesale plus carrier cost.
  - `fastest`: Selects the shortest delivery window.
  - `domestic_only`: Requires fulfillment inside the recipient country.
  - `customs_avoidance`: Avoids cross-border declarations and tariffs.
- **Catalog benchmark matrix**: Side-by-side pricing, domestic hub counts, and lead times across 10 apparel, drinkware, and home decor products.
- **Dispatch payload generator**: Builds order request JSON for Printify v1 orders and Gelato v2 orders.
- **Transit savings**: Records ground-versus-air miles saved through domestic fulfillment.

## How It Works

```mermaid
flowchart LR
    order[Order: sku + country + qty] --> router[router.py: score 5 rules]
    router --> printify[Printify quote]
    router --> gelato[Gelato quote]
    printify --> decision[RoutingDecision]
    gelato --> decision
    decision --> payload[payload_gen.py: dispatch JSON]
    decision --> api[server.py: REST + workstation]
    decision --> mcp[Model Context Protocol stdio server]
```

The HTTP server binds to `127.0.0.1` by default and accepts browser requests only from `localhost`, `127.0.0.1`, and `[::1]` origins.

## Install

```bash
git clone https://github.com/1nc0gn30/pod-smart-router.git
cd pod-smart-router
pip install -e .
```

Run without installing:

```bash
./bin/pod-smart-router --help
```

Requirements: Python 3.10 or newer. Runtime dependencies: none (standard library only). Tests: `pytest tests` (also `npm test`).

## Configuration

The routing engine and catalog benchmarks run offline with no API keys required.

| Variable | Default | Use |
| --- | --- | --- |
| `POD_ROUTER_PORT` | `8117` | Listening port for the HTTP daemon |
| `ZOTH_BIND_HOST` | `127.0.0.1` | Bind interface |
| `PRINTIFY_API_TOKEN` | — | Live Printify shop queries |
| `GELATO_API_KEY` | — | Live Gelato order submission |

## CLI and API Reference

| Area | Command / Route | Result |
| --- | --- | --- |
| CLI | `pod-smart-router status` | Daemon status, catalog count, rules |
| CLI | `pod-smart-router route --sku gildan_18000 --country GB --rule balanced` | Routing decision for one order |
| CLI | `pod-smart-router matrix` | Side-by-side Printify vs Gelato catalog |
| CLI | `pod-smart-router dispatch --sku gildan_18000 --country GB` | Printify v1 or Gelato v2 order JSON |
| CLI | `pod-smart-router server --port 8117` | Local HTTP workstation |
| CLI | `pod-smart-router --json` | Status and telemetry as JSON |
| REST | `GET /health`, `GET /api/health` | Service health and partner status |
| REST | `GET /api/catalog/matrix` | Benchmark product catalog |
| REST | `GET /api/rules` | Decision policy list |
| REST | `GET /api/savings?monthly_orders=100` | Projected savings estimate |
| REST | `GET /api/destinations`, `GET /api/stats` | Country codes and telemetry |
| REST | `POST /api/route` | Order routing request JSON |
| REST | `POST /api/dispatch` | Dispatch JSON generator |
| Model Context Protocol | `pod_route_order` | Fulfillment partner, costs, delivery estimate |
| Model Context Protocol | `pod_compare_pricing` | Side-by-side cost breakdown |
| Model Context Protocol | `pod_generate_dispatch_payload` | Printify or Gelato order body |
| Model Context Protocol | `pod_list_routing_rules` | Routing strategy list |
| Model Context Protocol | `pod_calculate_savings` | Monthly and annual savings projection |
| Model Context Protocol | `pod_get_factory_coverage` | Domestic coverage and customs risk by country |

The Model Context Protocol server uses stdio with JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`). Destinations: `US`, `CA`, `GB`, `DE`, `FR`, `IT`, `ES`, `AU`, `NZ`, `JP`, `NL`, `SE`, `GLOBAL`. Files: `src/pod_smart_router/server.py` serves `public/`; entry points are `server.py`, `bin/pod-smart-router`, and `bin/pod-smart-router-tui`.

<details>
<summary>Repository tree</summary>

```text
src/pod_smart_router/
├── catalog_matrix.py   # Benchmark product specs and regional hub availability
├── router.py           # Routing decision engine and scoring
├── payload_gen.py      # Dispatch payload generators (Printify v1 and Gelato v2)
├── partner_client.py   # Partner API client abstraction
├── mcp_server.py       # Model Context Protocol stdio server (6 tools)
├── server.py           # Loopback HTTP API plus static workstation from public/
└── cli.py              # pod-smart-router entry point
bin/pod-smart-router         # Runs the CLI from checkout
bin/pod-smart-router-tui     # Braille TUI and benchmark harness
public/                      # Browser workstation (routing playground and dispatch preview)
tests/                       # pytest suite (bind host, loopback guards, routing rules)
```

</details>

## Port

Default HTTP port: `8117`.

## License

MIT License. Engineered by **Neal Frazier Tech (`@1nc0gn30`) • [NullAI Platform](https://nullai.tech)**. Copyright (c) 2026 [Neal Frazier](https://nealfrazier.tech). 100% Free and Open-Access with zero paywalls.
Optional support: [Buy Us a Coffee (Stripe)](https://buy.stripe.com/3cIfZg27PdKo2D64Ocfw40X) · Solana Tip: `GG2eQbVh8ut1BK6j1A2tz7pSySdLpD38BgyEhGcxdXoK`.
