# Vendor Trust Intel — AI Training, Subprocessor & TPRM Policy Auditor

[![RapidAPI](https://img.shields.io/badge/RapidAPI-Vendor%20Trust%20Intel-0055FF?style=flat-square)](https://rapidapi.com/shikiv-ZkrHCuwAa/api/vendor-trust-intel)
[![Apify](https://img.shields.io/badge/Apify-Actor-97D700?style=flat-square)](https://apify.com/shikitoka/vendor-trust-auditor)
[![MCP](https://img.shields.io/badge/MCP-x402%20Streamable%20HTTP-7C3AED?style=flat-square)](https://mcp-vendor-trust.nandaleoardana.workers.dev/mcp)
[![Live Auditor](https://img.shields.io/badge/Live%20Demo-Web%20Auditor-10B981?style=flat-square)](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/)

Automated **B2B SaaS & AI Vendor Security Review (TPRM)** engine — powered by a private zero-LLM, zero-Chromium edge engine. Inspects Privacy Policies, Terms of Service, DPAs, Subprocessor Registers, and Trust Centers with **verbatim legal quotes and canonical source URLs**.

> **Try it live**: [Interactive Vendor Trust Auditor](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/?domain=cursor.com) · [Vendor Leaderboard](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/leaderboard)  
> **Embeddable Trust & AI-Privacy Badges**:  
> [![Vendor Trust](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/badge/cursor.com.svg)](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/audit/cursor.com)
> [![AI Privacy](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/badge/cursor.com.svg?metric=ai-privacy)](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/audit/cursor.com)

```markdown
![Vendor Trust](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/badge/YOURDOMAIN.com.svg)
![AI Privacy](https://rapidapi-vendor-trust.nandaleoardana.workers.dev/badge/YOURDOMAIN.com.svg?metric=ai-privacy)
```

---

## What It Extracts (`v1.1`)

- **AI Model Training Stance (`0%` Hallucination):** Polarity-aware classification (`prohibited`, `zdr_available`, `tier_split`, `opt_out`, `permitted`, `unspecified`) backed by exact `verbatimQuote` + `sourceUrl`.
- **Deep Trust Center Fingerprinting:** Detects **Vanta, SafeBase, Drata, Conveyor, Secureframe, Sprinto, Whistic, and OneTrust** via DNS CNAMEs + HTTP portal probes & embedded JSON hydration extraction (even behind CDN/Cloudflare CNAME flattening).
- **Subprocessor & 4th-Party AI Graph:** Maps upstream subprocessors across DPA/subprocessor tables, Trust Center JSON, legal prose, and DNS TXT verification records, highlighting 4th-party AI providers (`OpenAI`, `Anthropic`, `Google Vertex AI`, `AWS Bedrock`, `Cohere`, etc.).
- **Enterprise TPRM & Governance Controls:** Extracts numeric **Breach Notification SLA** (`hours`), **Data Residency & BYOK/CMEK** regions (`US`, `EU`, `UK`, `APAC`), **SSO/SAML**, **MFA**, **AES-256 / TLS Encryption**, **Pen-Test disclosures**, **Bug Bounty** (`HackerOne`, `Bugcrowd`), **Deletion Window SLA**, and cross-border transfer mechanisms (`SCCs`, `EU-US DPF`, `UK IDTA`, `BCRs`).
- **Compliance Attestations:** `SOC 2 Type II / Type I`, `ISO 27001`, `ISO 42001`, `GDPR`, `CCPA/CPRA`, `HIPAA / BAA`, `PCI-DSS`, `FedRAMP`, `EU AI Act` (with negation filtering).
- **10-Control SIG Lite / CSA CAIQ-v4 Redline Pack:** Pre-filled TPRM security questionnaire + lawyer-ready contract redline clauses (`POST /v1/redline`).
- **SHA-256 Policy Drift & Watchlist Alerts:** Cryptographic diffing (`POST /v1/diff`) and automated Slack/Discord webhook alerts (`POST /v1/watchlist`).

---

## 1. Use via RapidAPI (REST API)

- **RapidAPI Listing**: https://rapidapi.com/shikiv-ZkrHCuwAa/api/vendor-trust-intel
- **Free Sandbox Tier**: `100` requests/month (`BASIC`), paid plans from `$19/mo` (`PRO` 5,000 req)

```bash
curl -X POST "https://vendor-trust-intel.p.rapidapi.com/v1/audit" \
  -H "Content-Type: application/json" \
  -H "x-rapidapi-host: vendor-trust-intel.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY" \
  -d '{"target": "cursor.com"}'
```

**Endpoints (`openapi.json` v1.1.0):**
- `POST /v1/audit` — Full AI-training, Trust Center, compliance, subprocessors & enterprise controls report
- `POST /v1/subprocessors` — Subprocessor graph & 4th-party AI exposure map
- `POST /v1/redline` — Legal Redline checklist + 10-control SIG Lite / CSA CAIQ-v4 questionnaire
- `POST /v1/diff` — SHA-256 policy & subprocessor drift detection
- `POST /v1/compare` — Head-to-head procurement safety comparison (2–5 competing vendors)
- `POST /v1/audit/batch` — Batch audit up to 30 vendors in parallel
- `POST /v1/watchlist` — Register HTTPS webhook alerts for silent policy or subprocessor changes

OpenAPI specification: [`openapi.json`](./openapi.json)

---

## 2. Use via Hosted MCP + x402 USDC on Base

Connect Claude Desktop, Cursor, Windsurf, or autonomous procurement agents via Streamable HTTP (`tools/list` is free; tool execution settles pay-per-call via **x402 USDC on Base**):

```json
{
  "mcpServers": {
    "vendor-trust-intel": {
      "url": "https://mcp-vendor-trust.nandaleoardana.workers.dev/mcp"
    }
  }
}
```

Config file: [`mcp_config.json`](./mcp_config.json)  
Discovery manifests: [`/.well-known/agent.json`](https://mcp-vendor-trust.nandaleoardana.workers.dev/.well-known/agent.json) · [`/.well-known/mcp/server-card.json`](https://mcp-vendor-trust.nandaleoardana.workers.dev/.well-known/mcp/server-card.json)

| MCP Tool | x402 Price (Base USDC) | Description |
| :--- | :---: | :--- |
| `audit_vendor` | `$0.010` | Full vendor AI-training, Trust Center & TPRM audit |
| `extract_subprocessors` | `$0.015` | Subprocessor & 4th-party AI model provider graph |
| `diff_vendor_policy` | `$0.015` | SHA-256 policy & subprocessor drift check |
| `watch_vendor_policy` | `$0.015` | Subscribe Slack/Discord HTTPS webhook for drift alerts |
| `generate_redline_pack` | `$0.025` | Contract redline clauses + 10-control SIG Lite/CAIQ-v4 pack |
| `compare_vendors` | `$0.025+` | Compare 2–5 competing SaaS/AI vendors head-to-head |
| `audit_vendors_batch` | `$0.010/vendor` | Parallel audit up to 30 SaaS/AI vendors |

---

## 3. Use via Apify Store (Pay-Per-Event)

- **Apify Actor**: https://apify.com/shikitoka/vendor-trust-auditor
- **Pricing**: `$0.01` per successfully audited vendor (`vendor-audited` Pay-Per-Event; batches >30 are automatically chunked).

---

## 4. Use via Free n8n Procurement Workflow

Import [`n8n/vendor-procurement-tprm-audit.workflow.json`](./n8n/vendor-procurement-tprm-audit.workflow.json) into n8n, set `YOUR_RAPIDAPI_KEY`, and automatically block SaaS tools without `safe_for_enterprise` AI terms before onboarding.
