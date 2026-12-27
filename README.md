# VeriMesh — Open Agentic Web Trust Verifier & Multi-Agent Studio

**Live Demo:** [https://lab.crebre.com/verimesh/](https://lab.crebre.com/verimesh/)  
**Network Manifest:** [https://lab.crebre.com/verimesh/agent-network.json](https://lab.crebre.com/verimesh/agent-network.json)  
**Spec Conformance:** `worldwide-agentic-web-mvp-1.0` · `WebMCP/1.0` · 100% Client-Side Browser Execution  
**License:** MIT

VeriMesh is a browser-executed multi-agent studio for verifying open web agents and auditing SaaS/AI vendors. It runs a 4-agent due-diligence network directly in the browser—with zero backend storage—and lets anyone paste an external CORS-enabled Agent Manifest URL to live-validate its schema, inspect its origin/CORS posture, score its trustworthiness, and wire it into the live multi-agent topology.

---

## 10-Second Live Demo

1. Open **[https://lab.crebre.com/verimesh/](https://lab.crebre.com/verimesh/)**.
2. Click **Run Multi-Agent Audit** (runs immediately in **Live Demo Mode** with no API key required).
3. Watch the SVG topology animate live hops (`Orchestrator → Trust Verifier → Compliance Auditor → Risk Synthesizer`) while real-time WebMCP JSON-RPC traces stream in the right pane and generate an exportable **Go / Conditional / No-Go Scorecard**.
4. *(Optional)* Paste any external CORS-enabled agent manifest URL into **Connect External Agent** to validate it live and attach it as Node #5, or open **BYOK Settings** to run with your own **Google Gemini** or **OpenAI** key directly from the browser.

---

## Architecture

VeriMesh is intentionally zero-build and 100% static (`HTML` / `CSS` / `JS` / `JSON`). Every agent call, manifest fetch, and LLM request executes directly in the user's browser.

### 4 Built-In Agents + Dynamic External Slot

| Agent | Manifest | Role | WebMCP Tools |
| :--- | :--- | :--- | :--- |
| **Orchestrator Agent** (`verimesh-orchestrator`) | [`agents/orchestrator.json`](https://lab.crebre.com/verimesh/agents/orchestrator.json) | Plans the audit DAG, dispatches WebMCP tool calls, and enforces Human-in-the-Loop (HITL) approval before external cross-origin calls. | `plan_audit_workflow`, `dispatch_agent_call` |
| **Trust & Origin Verifier** (`verimesh-trust-verifier`) | [`agents/trust-verifier.json`](https://lab.crebre.com/verimesh/agents/trust-verifier.json) | Executes live cross-origin `fetch()`, validates manifest schemas, checks HTTPS/CORS posture, and computes a weighted 0–100 Trust Score. | `verify_agent_manifest`, `inspect_cors_origin` |
| **Compliance & Policy Auditor** (`verimesh-compliance-auditor`) | [`agents/compliance-auditor.json`](https://lab.crebre.com/verimesh/agents/compliance-auditor.json) | Evaluates disclosures against the 4-pillar Open Agentic Web Compliance Rubric (BYOK privacy, data residency, open standards, HITL controls). | `audit_policy_rubric`, `flag_compliance_gaps` |
| **Risk & Scorecard Synthesizer** (`verimesh-risk-synthesizer`) | [`agents/risk-synthesizer.json`](https://lab.crebre.com/verimesh/agents/risk-synthesizer.json) | Aggregates telemetry into an executive `GO` / `CONDITIONAL` / `NO-GO` scorecard exportable as JSON or Markdown. | `generate_scorecard`, `export_audit_report` |
| **External Cross-Origin Agent** *(Dynamic)* | User-supplied HTTPS URL | Discovered live via browser `fetch(url, { mode: 'cors' })`, scored by `Trust Verifier`, and attached as Node #5 on the topology graph. | Inspected dynamically from external manifest |

### Privacy & BYOK Execution Model
- **Zero backend storage:** API keys are kept strictly in browser `sessionStorage` with a 1-click **Clear Key** control.
- **Direct browser-to-LLM calls:** Supports **Google Gemini** (`generativelanguage.googleapis.com`) and **OpenAI** (`api.openai.com`).
- **Deterministic Live Demo Mode:** Judges and visitors can run the full 4-agent workflow and real cross-origin `fetch()` discovery without entering an API key.

---

## Specification Conformance (`worldwide-agentic-web-mvp-1.0` & `WebMCP/1.0`)

- **Network Manifest:** [`agent-network.json`](https://lab.crebre.com/verimesh/agent-network.json) declares `spec_version: "worldwide-agentic-web-mvp-1.0"`, `protocol: "WebMCP/1.0"`, `execution_model`, `discovery`, `cors_policy`, and absolute `manifest_url` pointers for all 4 agents.
- **Individual Agent Manifests:** Each JSON file under `agents/` conforms to `https://agentic-web.org/schemas/agent-manifest.v1.json` with `id`, `role`, `origin`, `endpoint`, `capabilities`, `webmcp_tools` (typed `input_schema` & `output_schema`), and `trust_policy`.
- **WebMCP Tool Registration:** Registers local tools via `navigator.modelContext` (when present) with an in-browser WebMCP registry fallback and live JSON-RPC protocol trace logging.

---

## CORS Headers & Verification

All manifest JSON files are served over HTTPS with open cross-origin access so any external agent or browser studio can discover VeriMesh:

```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, OPTIONS
Content-Type: application/json
```

Verify from any terminal:

```bash
curl -I https://lab.crebre.com/verimesh/agent-network.json
curl -I https://lab.crebre.com/verimesh/agents/orchestrator.json
```

---

## Repository / Bundle Layout

```text
verimesh/
├── index.html                      # Self-contained browser app (UI, SVG topology, WebMCP bus, BYOK)
├── agent-network.json              # Worldwide Agentic Web root network manifest
├── agents/
│   ├── orchestrator.json           # Orchestrator Agent manifest
│   ├── trust-verifier.json         # Trust & Origin Verifier manifest
│   ├── compliance-auditor.json     # Compliance & Policy Auditor manifest
│   └── risk-synthesizer.json       # Risk & Scorecard Synthesizer manifest
├── favicon.svg                     # Vector brand icon
├── cover_banner.jpg                # 1280x720 16:9 social/Devpost cover banner
└── README.md                       # Documentation
```

### Local Run

Serve the directory with any static HTTP server (required for `fetch()` on local JSON manifests):

```bash
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:8080/`.
