# Lattice

**The Autonomous Design Mesh for Adobe Express.**

Lattice turns every Adobe Express design from a static file into a continuously reconciled software artifact — one that keeps itself aligned with live business data, brand rules, and the outside world, without a human editing it.

Built on three layers:

| Layer | What it does |
| --- | --- |
| **MCP Host Bridge** | Exposes the Express canvas to external AI agents (Claude Desktop, ChatGPT, custom frameworks) as addressable MCP resources and tools. |
| **Reconciliation Engine** | A Kubernetes-style control loop that diffs a declarative spec against the live document every 5 seconds and applies surgical patches on drift. |
| **Agent Swarm** | Scout → Strategist → Visualist → Compliance → Deploy agents on a shared message bus, watching CRM, analytics, and news feeds. |

## Contents

- `index.html` — single-page site (dark, dependency-free, self-contained)
- `Lattice_Technical_Architecture_v1.pdf` — technical whitepaper
- `whitepaper/whitepaper.html` — whitepaper source (renders to the PDF via headless Chrome)

## Status

Pre-seed. A working proof of concept connects an Express canvas to a Salesforce sandbox and auto-updates text layers as opportunity stages change. Public beta targeted for **September 2026**.

## Local preview

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## Rebuilding the whitepaper PDF

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="Lattice_Technical_Architecture_v1.pdf" \
  "file://$PWD/whitepaper/whitepaper.html"
```

## Contact

Areeb Abdul Ghani — areebghani359@gmail.com — Bengaluru, India
