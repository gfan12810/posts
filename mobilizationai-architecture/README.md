# MobilizationAI — System Architecture

System architecture diagrams for **MobilizationAI ("Globie")**, a production AI-powered donor intelligence assistant built on Microsoft Teams.

## What is MobilizationAI?

A Teams bot that gives nonprofit fundraising staff AI-powered capabilities:
- **Donor Research** — 2-page intelligence briefs with giving trends, risk analysis, and recommended asks
- **Mobilization** — Draft outreach, log activities, create calendar events, send emails
- **Campaign Builder** — Segmented donor campaigns (event, digital, direct mail) with DonorSearch targeting
- **At-Risk Analysis** — Identify lapsed donors and surface reactivation opportunities

## Architecture Overview

![Architecture Diagram](architecture.png)

### Tech Stack

| Layer | Technology |
|-------|-----------|
| **Interface** | Microsoft Teams |
| **Bot Framework** | Azure Bot Service + Bot Framework SDK |
| **Runtime** | Azure Container Apps (Python / aiohttp) |
| **AI Inference** | Claude Sonnet 4.6 via Azure AI Foundry (zero retention) |
| **CRM** | Salesforce NPSP (per-user OAuth) |
| **Productivity** | Microsoft 365 — Outlook, SharePoint, Calendar (per-user Graph) |
| **Storage** | Azure Blob Storage (bot state, telemetry capture, corrections) |
| **Observability** | Application Insights (OpenTelemetry) |
| **Self-Improvement** | Correction digest, pilot analytics, auto-improve engine (L2) |

### Key Design Principles

1. **Per-user OAuth** — Every operation uses the current user's own identity on Salesforce and Microsoft 365. No service account god-mode.
2. **Zero retention AI** — Claude Sonnet 4.6 hosted via Azure AI Foundry with zero data retention enforced at the tenant boundary.
3. **Defense-in-depth** — System prompt guardrails + tool-layer SOQL sanitization + activity handler auth recovery.
4. **Externalized skills** — Markdown-based skill definitions, hot-reloadable from blob storage without redeployment.
5. **Durable telemetry** — Every turn captured as JSONL for offline analysis, pattern detection, and self-improvement.

## Diagram Formats

| File | Format | Use Case |
|------|--------|----------|
| `architecture.d2` | [D2](https://d2lang.com/) source | Edit and re-render (`d2 architecture.d2 architecture.svg`) |
| `architecture.drawio` | draw.io XML | Import into Lucidchart, draw.io, or diagrams.net |
| `architecture.svg` | SVG (from D2) | Scalable vector — embed in docs or presentations |
| `architecture.png` | PNG (from D2) | Quick preview |
| `architecture.mmd` | Mermaid | Embed in GitHub markdown or Mermaid-compatible tools |

## Author

George Fan — Associate Director of IT, Global Refuge
