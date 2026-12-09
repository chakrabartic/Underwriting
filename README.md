# Explainable AI Underwriting Workbench

A multi-agent pipeline for commercial insurance underwriting on Google Cloud. It turns a submission document into priced quote options and makes every result traceable: each number comes from a versioned rule, and each AI-written sentence cites the evidence behind it.

Machine learning handles the unstructured work: Document AI extracts fields from the submission, and Gemini writes the risk summary. Pricing, risk scoring, and routing are done by a deterministic rules engine that never calls a model, and every model-written claim is checked against the evidence before it is stored or shown. Results stream live to a browser workbench where underwriters can inspect the evidence behind each pricing factor, resolve referrals, and export a sealed audit pack.

> [!NOTE]
> The app runs fully offline by default. Built-in sandbox adapters stand in for Document AI, BigQuery, Apigee, and Gemini, so you can run the whole pipeline and the test suite without a cloud account. See [Execution modes](#execution-modes).

## Contents

- [Highlights](#highlights)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Using the workbench](#using-the-workbench)
- [Sandbox scenarios](#sandbox-scenarios)
- [Underwriting rules](#underwriting-rules)
- [Mechanical grounding](#mechanical-grounding)
- [Quote lifecycle](#quote-lifecycle)
- [Tool authorization](#tool-authorization)
- [API reference](#api-reference)
- [Configuration](#configuration)
- [Execution modes](#execution-modes)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Deploying to Google Cloud](#deploying-to-google-cloud)
- [Observability](#observability)
- [Extending the system](#extending-the-system)
- [Known limitations](#known-limitations)
- [Specifications and design docs](#specifications-and-design-docs)
- [Troubleshooting](#troubleshooting)

## Highlights

- **Deterministic, auditable pricing.** The Symbolic Rating Engine uses exact decimal arithmetic rounded to the cent, tags every adjustment with a rule ID, and returns SHA-256 digests of its inputs and outputs, so identical inputs provably produce identical results. A test parses the module's source to make sure it imports no model or network libraries.
- **Mechanical grounding.** Each sentence in the AI risk summary must cite registered evidence: a Document AI field, an Apigee data point, or a rule ID. Claims with missing or unknown citations, or with numbers that don't appear in the cited evidence, are blocked before they reach storage or the UI.
- **No orphaned quotes.** Every submission moves through an explicit lifecycle state machine. Illegal transitions are rejected, and a stage failure before routing moves the quote to `FAILED_QUARANTINED` instead of leaving it half-processed.
- **Least-privilege tool calls.** Every tool call goes through an agent gateway that issues a short-lived signed token scoped to one agent, one quote, and specific permissions. Every allow and deny decision is logged, and the quote's audit pack includes its authorization ledger.
- **Explainable workbench.** A live execution trace, an agent topology view, factor-by-factor pricing, clickable evidence citations, a referral console for underwriter decisions, and audit pack inspection.
- **Fast, hermetic tests.** 33 tests (unit, property-based, security, fault injection, concurrency stress, and architecture rules) run offline in under a second.
- **Infrastructure as code.** Terraform for the target Google Cloud topology, covering all nine services named in the specification.

## How it works

### Pipeline

The Supervisor Orchestrator (`backend/orchestrator.py`) runs seven agents in a fixed order and streams progress to the workbench as JSON-RPC 2.0 frames over Server-Sent Events (SSE).

```mermaid
flowchart TD
    UI["Workbench UI"] -->|"/api/chat/stream"| SUP["Supervisor Orchestrator"]
    SUP -.->|"JSON-RPC 2.0 over SSE"| UI
    SUP --> S1["1 · Intake and Clearance: Document AI, BigQuery"]
    S1 --> S2["2 · Appetite and Eligibility: carrier rules"]
    S2 --> S3["3 · Data Enrichment: Apigee"]
    S3 --> S4["4 · Symbolic Rating Engine: no model calls"]
    S4 --> S5["5 · Exposure and Risk Summary: Gemini"]
    S5 --> GG{"Grounding Gateway"}
    GG -->|"cited and attested"| S6["6 · Quote Generation"]
    GG -.->|"uncited or unattested"| BLK["Blocked and logged"]
    S6 --> RT{"Rating decision"}
    RT -->|"STP"| STP["QUOTED_STP"]
    RT -->|"REFERRAL"| REF["REFERRAL_QUEUE"]
    RT -->|"DECLINE"| DEC["DECLINED"]
    STP --> S7["7 · Audit and Compliance"]
    REF --> S7
    DEC --> S7
    S7 --> MEM[("Epistemic Memory")]
```

What the diagram doesn't show:

- **Rating runs before the summary.** The summary agent receives the engine's rule IDs and results as citable evidence, so it can restate the price but never compute or invent a number.
- **Every tool call is authorized.** Document AI, BigQuery, Apigee, Gemini, and the rules engines are all called through the [agent gateway](#tool-authorization).
- **Stages 1 through 6 each advance the quote's lifecycle state** in Epistemic Memory, and stage 7 attaches the sealed audit pack. If a stage fails before the quote is routed, the quote is quarantined and the stream ends with an `onWorkflowError` frame.
- **Ineligible submissions are still rated.** The rating engine converts an `INELIGIBLE` appetite result into a `DECLINE` (rule `RATE_RULE_099_DECLINE_THRESHOLD`), so declined submissions get the same complete audit pack as quoted ones.

### Agents

| # | Agent | Module | Responsibility | Model use |
|---|---|---|---|---|
| 1 | Intake and Clearance | `backend/agents/intake.py` | Validates the `gs://` URI, extracts fields with Document AI (each with page, bounding box, and confidence), and registers the quote in BigQuery | None |
| 2 | Appetite and Eligibility | `backend/agents/appetite.py` | Applies carrier appetite rules and returns `ELIGIBLE`, `REFERRAL`, or `INELIGIBLE` with the rule IDs that fired | None |
| 3 | Data Enrichment | `backend/agents/enrichment.py` | Fetches property characteristics and five-year loss history through Apigee, and makes sure each field carries a JSON path and citation URI | None |
| 4 | Symbolic Rating Engine | `backend/agents/rating_engine.py` | Computes the premium, risk score, and STP, referral, or decline decision with exact decimal math and SHA-256 replay digests | None; a test blocks model and network imports |
| 5 | Exposure and Risk Summary | `backend/agents/exposure.py` | Requests a JSON list of cited assertions and passes them through the Grounding Gateway | Gemini (`gemini-4-hydrogen`) in GCP mode; a deterministic synthesizer in sandbox mode |
| 6 | Quote Generation | `backend/agents/quote_gen.py` | Builds Standard, Premium, and Economy tiers from the rated premium; issues no tiers for declines | None |
| 7 | Audit and Compliance | `backend/agents/audit.py` | Compiles the regulator audit pack and seals it with a SHA-256 digest | None |

### Supporting components

| Component | Module | Role |
|---|---|---|
| Supervisor Orchestrator | `backend/orchestrator.py` | Runs the stages, records lifecycle transitions, emits SSE frames, times each stage, runs `callback_context` lifecycle hooks, and quarantines failures |
| Grounding Gateway and Citation Registry | `backend/grounding.py` | Registers citable evidence for each quote and validates model assertions against it |
| Agent Gateway and identity provider | `backend/security.py` | Issues and verifies scoped, signed, short-lived tokens and keeps the authorization ledger |
| Epistemic Memory | `backend/memory.py` | Per-quote dossier: lifecycle state, state history, stage outputs, citations, and timestamped notes |
| Metrics | `backend/metrics.py` | Workflow outcomes, grounding counts, and per-stage latency |
| Domain models | `backend/models.py` | Pydantic schemas, lifecycle states and allowed transitions, canonical hashing, money rounding |
| Ports and adapters | `backend/ports.py`, `backend/adapters.py` | Interfaces for Document AI, BigQuery, Apigee, and Gemini, each with a sandbox and a GCP implementation |
| Configuration | `backend/config.py` | Immutable settings loaded and validated from environment variables |
| Runtime compatibility | `backend/compat.py` | Optional `a2a.types` alignment and the ADK `callback_context` signature check |
| HTTP API | `backend/app.py` | Flask app factory with REST and SSE endpoints and security headers |
| Workbench | `frontend/` | Single-page UI: SSE client, component factory, evidence inspector, referral console |

### Reference architecture

![Reference architecture diagram: Duck Creek Underwriting Intelligence v2](multiagent_architecture.jpeg)

The diagram shows the target architecture. This repository implements its core path; the table maps each component to what exists in the code today.

✅ implemented · 🟡 partially implemented · ⬜ not yet implemented

| Diagram component | Implementation | Status |
|---|---|---|
| Underwriter portal, SSE stream engine, A2UI component factory, topology monitor | `frontend/` | ✅ |
| Lead Underwriting Orchestrator | `orchestrator.py`: fixed sequential pipeline with live telemetry; no FCoT 2.0 planning or phase-gate checkpoints | 🟡 |
| Zero-Trust Security Gateway | `security.py`: in-process signed tokens; no Envoy mTLS or SPIRE-issued identities | 🟡 |
| Shared Epistemic Memory Bank | `memory.py`: in-process store with citations; no Merkle root | 🟡 |
| 01 Intake Document AI Agent | `agents/intake.py` | ✅ |
| 02 Clearance and Sanctions Agent (OFAC) | None | ⬜ |
| 03 Appetite and Eligibility Agent | `agents/appetite.py` | ✅ |
| 04 Data Enrichment Agent | `agents/enrichment.py`: property and claims data; no FEMA flood or ISO PPC sources | 🟡 |
| 05 Exposure Analysis Agent | `agents/exposure.py`: grounded narrative summary; no COPE or PML modeling | 🟡 |
| 06 Loss History Agent | Part of `agents/enrichment.py`: five-year claim count and total incurred; no loss triangles | 🟡 |
| 07 Pure Symbolic Rating Engine | `agents/rating_engine.py` | ✅ |
| 08 Quote Structuring Agent | `agents/quote_gen.py` | ✅ |
| 09 Grounding Compliance Agent | `grounding.py`, built as a gateway rather than an agent | ✅ |
| 10 Triage and Referral Agent | Routing in `orchestrator.py`, plus the referral console and decision API | ✅ |
| 11 Quote Lifecycle Agent | State machine in `memory.py`; no watchdog for stalled quotes | 🟡 |
| 12 Audit and Governance Agent | `agents/audit.py`: SHA-256 seal; no Merkle tree | 🟡 |
| Duck Creek PAS instant binding | `APPROVE_BIND` records `BOUND` locally; no PAS integration | ⬜ |
| Versioned ISO actuarial rulesets | One illustrative rule set (`v1.4.2`) | ⬜ |

## Quick start

**Prerequisites:** Python 3.11 or newer (developed and tested on 3.14). No cloud account is needed.

```bash
git clone https://github.com/chakrabartic/Underwriting.git
cd Underwriting
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
python -m backend.app
```

Open <http://localhost:5000> and click **Launch Workflow**.

Run the test suite:

```bash
pytest
```

Call the API from another terminal:

```bash
# Run the full pipeline and stream its 12 SSE frames
curl -N -X POST http://localhost:5000/api/chat/stream \
  -H 'Content-Type: application/json' \
  -d '{"prompt": "Evaluate commercial logistics submission for Acme Corp", "session_id": "demo"}'

# List quotes and lifecycle counts
curl http://localhost:5000/api/quotes
```

## Using the workbench

The workbench has three columns: the quote queue and agent topology on the left, the execution trace and results in the center, and the evidence inspector on the right.

1. Choose a scenario from the menu at the bottom (or type your own prompt) and click **Launch Workflow**.
2. Follow progress in the execution trace (agent messages and authorized tool calls) and in the **Multi-Agent Mesh Topology** panel (one card per delegation).
3. When the run finishes, a tabbed result card appears:
   - **Risk Summary**: verified assertions, each followed by citation pills
   - **Pricing & Factors**: every rule that changed the premium, its dollar impact, and the evidence it used
   - **Quote Options**: deductible and premium for each tier (empty for declines)
   - **Audit Trail**: audit ID, engine version, pack digest, and the rules that fired
4. Click a citation pill to open its evidence in the **Evidence Drill-Down** panel: the Document AI page and bounding box, the Apigee endpoint and JSON path, or the rule's metadata.
5. In the **Referral Console**, enter a rationale and choose **Approve & Bind**, **Request Info**, or **Decline**. The quote moves to its new state and the audit pack is re-sealed with your decision. **Inspect Sealed Audit Pack** shows the current pack. The buttons are disabled once a quote reaches a terminal state.
6. The **Quote Lifecycle Queue** and the counters above it list every quote handled by the running server. Click a quote to reload its dossier from memory.

## Sandbox scenarios

In the default `local_sandbox` mode, keywords in the prompt (or in the `gcs_uri` file name, if you pass one) select one of three built-in submissions. The workbench's scenario menu offers all three.

| | STP | Referral | Decline |
|---|---|---|---|
| **Selected by** | `stp`, `low-risk`, `low_risk`, `retail`, `book` | any other prompt (default) | `decline`, `hazmat`, `pyrotechnic`, `chemical`, `ineligible` |
| **Applicant** | Harborview Books & Stationery LLC | Acme Corp Logistics | Apex Pyrotechnics & HazMat Chemical Corp |
| **Revenue** | \$1,250,000 | \$5,400,000 | \$18,500,000 |
| **Construction, roof age** | Fire Resistive, 6 years | Masonry Non-Combustible, 22 years | Frame, 34 years |
| **Claims in 5 years, total incurred** | 0, \$0 | 1, \$15,000 | 4, \$240,000 |
| **Appetite (rules)** | `ELIGIBLE` (000) | `REFERRAL` (001, 002) | `INELIGIBLE` (003, 002) |
| **Pricing rules fired** | 000, 008 | 000, 012, 025 | 000, 009, 012, 025, 031, 099 |
| **Adjusted premium** | \$4,500.00 | \$7,500.00 | \$14,250.00 |
| **Risk score** | 48.0 | 71.0 | 100.0 |
| **Final state** | `QUOTED_STP` | `REFERRAL_QUEUE` | `DECLINED` |
| **Tiers: Standard / Premium / Economy** | \$4,500 / \$5,175 / \$3,825 | \$7,500 / \$8,625 / \$6,375 | None (decline notice) |

Keywords are matched case-insensitively, and STP keywords are checked first. Rule numbers refer to the tables in [Underwriting rules](#underwriting-rules).

## Underwriting rules

All rules live in code. They are illustrative, not actuarial.

### Appetite rules

`backend/agents/appetite.py` matches keywords in the business name and occupancy type (case-insensitive) and checks revenue. The most severe outcome wins: `INELIGIBLE`, then `REFERRAL`, then `ELIGIBLE`.

| Rule | Trigger | Outcome |
|---|---|---|
| `APP_RULE_003_PROHIBITED_HAZARD_CLASS` | pyrotechnic, hazmat, munitions, explosive, or nuclear | `INELIGIBLE` |
| `APP_RULE_004_EXCESS_REVENUE_CAP` | Revenue over \$25,000,000 | `INELIGIBLE` |
| `APP_RULE_001_LOGISTICS` | logistics, warehousing, trucking, or freight | `REFERRAL` |
| `APP_RULE_002_HIGH_REVENUE` | Revenue over \$5,000,000, up to \$25,000,000 | `REFERRAL` |
| `APP_RULE_005_UNVERIFIED_REVENUE_DATA` | Revenue present but not parseable | `REFERRAL` |
| `APP_RULE_000_STANDARD_ELIGIBLE` | No other rule fired | `ELIGIBLE` |

### Pricing rules

`backend/agents/rating_engine.py` implements rule set `v1.4.2`. The base premium is \$5,000.00, all amounts are exact decimals rounded half-up to the cent, and the adjusted premium never drops below \$500.00.

| Rule | Condition | Premium adjustment |
|---|---|---|
| `RATE_RULE_000_BASE_RATE` | Always | \$5,000.00 base |
| `RATE_RULE_008_FIRE_RESISTIVE_CREDIT` | Construction is Fire Resistive | −\$500.00 |
| `RATE_RULE_009_FRAME_CONSTRUCTION_SURCHARGE` | Construction is Frame | +\$1,250.00 |
| `RATE_RULE_012_ROOF_AGE_SURCHARGE` | Roof older than 20 years | +\$1,500.00 |
| `RATE_RULE_025_CLAIMS_HISTORY_SURCHARGE` | One or more claims in 5 years | +\$1,000.00 per claim |
| `RATE_RULE_031_SEVERE_LOSS_LOAD` | Five-year total incurred over \$100,000 | +\$2,500.00 |
| `RATE_RULE_099_DECLINE_THRESHOLD` | A decline was triggered (see below) | None; marks the decline |

**Risk score**, from 0 to 100 with one decimal place:

```text
score = 50 + 0.5 × roof_age_years + 10 × claims_last_5_years + construction_adjustment
construction_adjustment = −5 for Fire Resistive, +10 for Frame, 0 otherwise
(clamped to the range 0–100)
```

**Decision:**

| Decision | When |
|---|---|
| `DECLINE` | Appetite is `INELIGIBLE`, or the score is 85 or higher |
| `REFERRAL` | Appetite is `REFERRAL`, or the score is 60 or higher |
| `STP` | Otherwise |

Missing inputs count as zero (no surcharge or adjustment). Negative or non-numeric inputs raise an error, which the rating API returns as HTTP 400.

**Replay digests.** `input_digest` is a SHA-256 hash of the canonical JSON of the engine version, base rate, extracted data, enrichment data, and appetite decision. `output_digest` hashes the input digest together with every output field. Identical inputs under the same rule version always produce identical digests.

### Quote tiers

`backend/agents/quote_gen.py` derives three tiers from the adjusted premium without altering it:

| Tier | Deductible | Premium | Rule |
|---|---|---|---|
| Standard | \$1,000 | 1.00 × adjusted premium | `QUOTE_TIER_RULE_STD_100` |
| Premium | \$500 | 1.15 × adjusted premium | `QUOTE_TIER_RULE_PRM_115` |
| Economy | \$2,500 | 0.85 × adjusted premium | `QUOTE_TIER_RULE_ECO_085` |

Declined submissions get no tiers. They return status `DECLINED_NO_QUOTE` and a decline-notice URI in place of the proposal URI.

## Mechanical grounding

After rating, the orchestrator builds a **Citation Registry** (`backend/grounding.py`) for the quote. It holds every piece of evidence the summary is allowed to cite:

| URI scheme | Example | Evidence recorded |
|---|---|---|
| `docai://` | `docai://QTE-C7B58576/page/2/revenue` | Document AI value, page, bounding box, confidence |
| `apigee://` | `apigee://QTE-C7B58576/v1/claims#claims_last_5_years` | Apigee value, endpoint, JSON path |
| `rule://appetite/` | `rule://appetite/APP_RULE_002_HIGH_REVENUE` | Appetite rule and decision |
| `rule://rating/` | `rule://rating/v1.4.2/RATE_RULE_012_ROOF_AGE_SURCHARGE` | Rating rule, engine version, premium, score, decision |

The summary agent must return assertions shaped like `{"claim_text": "...", "citation_uris": ["..."]}`. The **Grounding Gateway** checks each one in order:

1. `claim_text` is not empty.
2. At least one citation is given.
3. Every cited URI exists in this quote's registry. URIs that were never registered, or that belong to another quote, fail.
4. Every number in the claim (amounts, counts, percentages) appears in the cited evidence. Version strings and rule IDs are ignored.

For example, a claim that cites the real revenue field but states "\$9,900,000" is blocked with the reason `Numeric hallucination blocked; unattested quantity(ies) ['9900000'] not present in cited evidence ...`.

The gateway has two modes:

- **Runtime mode** (used by the pipeline): failing assertions are removed and recorded with their reason. If none survive, the stage fails and the quote is quarantined.
- **Strict mode** (`GroundingGateway(strict_mode=True)`, used by the CI tests): any failing assertion raises `GroundingViolationError`.

The grounding report, listing verified and blocked assertions with reasons, is stored with the quote, included in the audit pack, and counted in `/api/metrics`. Only verified assertions reach the workbench, where each is rendered with clickable citation pills.

> [!NOTE]
> The gateway checks citations and numbers mechanically. It does not judge the meaning of qualitative wording. The LLM-as-a-judge evaluation described in spec 06 is not implemented yet.

## Quote lifecycle

Epistemic Memory (`backend/memory.py`) enforces the lifecycle states and transitions defined in `backend/models.py`:

```mermaid
stateDiagram-v2
    [*] --> INTAKE
    INTAKE --> CLEARED
    CLEARED --> APPETITE_EVALUATED
    APPETITE_EVALUATED --> ENRICHED
    APPETITE_EVALUATED --> DECLINED
    ENRICHED --> RATED
    RATED --> SUMMARIZED
    SUMMARIZED --> QUOTED_STP
    SUMMARIZED --> REFERRAL_QUEUE
    SUMMARIZED --> DECLINED
    QUOTED_STP --> BOUND
    QUOTED_STP --> DECLINED
    REFERRAL_QUEUE --> BOUND
    REFERRAL_QUEUE --> DECLINED
    REFERRAL_QUEUE --> INFO_REQUESTED
    INFO_REQUESTED --> REFERRAL_QUEUE
    INFO_REQUESTED --> BOUND
    INFO_REQUESTED --> DECLINED
    BOUND --> [*]
    DECLINED --> [*]
    FAILED_QUARANTINED --> [*]
    note right of FAILED_QUARANTINED
        Entered from any in-flight state
        (INTAKE through SUMMARIZED) when a stage fails
    end note
```

`BOUND`, `DECLINED`, and `FAILED_QUARANTINED` are terminal. Every transition is appended to the quote's state history together with a timestamped memory note (author, stage, summary, payload), so the full causal chain is available when an underwriter opens the quote.

**Underwriter decisions** are made through `POST /api/quotes/{quote_id}/decision`:

| Action | New state | Allowed from |
|---|---|---|
| `APPROVE_BIND` | `BOUND` | `QUOTED_STP`, `REFERRAL_QUEUE`, `INFO_REQUESTED` |
| `REQUEST_INFO` | `INFO_REQUESTED` | `REFERRAL_QUEUE` |
| `DECLINE` | `DECLINED` | `QUOTED_STP`, `REFERRAL_QUEUE`, `INFO_REQUESTED` |

Any other transition is rejected with HTTP 409. After each decision, the audit pack is rebuilt and re-sealed with the decision included. The state machine also allows `INFO_REQUESTED` to return to `REFERRAL_QUEUE`, but no API action triggers that yet.

## Tool authorization

`backend/security.py` models the Agent Identity and Agent Gateway flow from spec 04 inside the application process. Before any tool runs, `AgentGatewayProxy` obtains a token from `SpiffeIdentityProvider` and verifies it. Each token:

- names the agent with a SPIFFE-style ID: `spiffe://<trust-domain>/ns/underwriting/sa/<AgentName>`
- is bound to a single quote ID
- carries only the requested scopes, each of which must be allowed for that agent
- expires after `AGENT_TOKEN_TTL_SECONDS` (default 300)
- is signed with HMAC-SHA256

**Capability matrix:**

| Agent | Allowed scopes |
|---|---|
| `IntakeClearanceAgent` | `docai:extract_entities`, `bigquery:register_quote`, `gcs:read_submission`¹ |
| `AppetiteEligibilityAgent` | `rules:evaluate_appetite` |
| `DataEnrichmentAgent` | `apigee:fetch_property`, `apigee:fetch_claims` |
| `SymbolicRatingEngine` | `rules:calculate_rating` (no network or model scopes) |
| `ExposureRiskSummaryAgent` | `genai:synthesize_summary` |
| `QuoteGenerationAgent` | `gcs:write_quote_proposal` |
| `AuditComplianceAgent` | `audit:compile_pack`, `bigquery:write_audit`¹ |

¹ Granted, but not used by any code path yet.

The gateway denies, and records, any call where the agent is unknown, a scope isn't allowed for the agent, the signature doesn't match, the token has expired, the token was issued for a different quote (a confused-deputy replay), or the required scope is missing. A normal run records nine authorized calls per quote. The quote's ledger entries (time, token ID, SPIFFE ID, agent, quote, tool, scope, result, and reason) are included in its audit pack under `security_tool_traces`, and denial counts appear in `/api/metrics`.

> [!IMPORTANT]
> This is an in-process model. The signing key is generated randomly when the process starts, and tokens are verified in the same process. It does not obtain SVIDs from SPIRE or route calls through Envoy. See [Known limitations](#known-limitations).

## API reference

All endpoints return JSON except `/` (HTML) and `/api/chat/stream` (SSE). Every response includes `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: strict-origin-when-cross-origin`. CORS on `/api/*` is limited to `CORS_ALLOWED_ORIGINS`.

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Workbench UI |
| `GET` | `/healthz` | Liveness probe: `{"status": "ok"}` |
| `GET` | `/readyz` | Readiness probe: execution mode, rating engine version, Gemini model, and `a2a` compatibility status |
| `GET` | `/api/session` | A new session ID and its TTL |
| `GET` | `/api/metrics` | Operational metrics (see [Observability](#observability)) |
| `GET`, `POST` | `/api/chat/stream` | Runs the full pipeline and streams JSON-RPC 2.0 frames as SSE |
| `POST` | `/api/rating/calculate` | Runs the rating engine on its own |
| `GET` | `/api/quotes` | Lists quotes (optional filters: `state`, `session_id`) with counts by state |
| `GET` | `/api/quotes/{quote_id}` | Full dossier: state history, stage outputs, citations, and memory notes |
| `GET` | `/api/quotes/{quote_id}/audit` | The current audit pack |
| `POST` | `/api/quotes/{quote_id}/decision` | Records an underwriter decision |

> [!WARNING]
> The API has no authentication, and the underwriter's identity is taken from the request body. Put the service behind an authenticating proxy, such as Identity-Aware Proxy, before exposing it.

### Run the pipeline

`POST /api/chat/stream` takes a JSON body. `GET /api/chat/stream` takes the same fields as query parameters, which is what the workbench's `EventSource` uses.

| Field | Required | Notes |
|---|---|---|
| `prompt` | No | Up to 4,000 characters. In sandbox mode, its keywords select the scenario. |
| `session_id` | No | Up to 128 characters. Defaults to `system-generated-durable-id`. |
| `gcs_uri` | No | Must be `gs://<bucket>/<object>`. Defaults to a scenario file in `SUBMISSIONS_BUCKET`. |

Invalid input returns HTTP 400 before streaming starts. Once the stream has started, pipeline failures arrive as an `onWorkflowError` frame rather than an HTTP error. The response uses `Content-Type: text/event-stream` with `Cache-Control: no-cache` and `X-Accel-Buffering: no`.

### SSE event protocol

Each event is one line of the form `data: <JSON-RPC 2.0 notification>` followed by a blank line.

| Method | Sent | Key params |
|---|---|---|
| `onAgentThought` | At workflow start | `author`, `quote_id`, `message` |
| `onAgentDelegation` | Before each of the seven stages | `author`, `target`, `quote_id`, `message` |
| `onToolCall` | After the Intake and Enrichment tool calls | `author`, `tool`, `quote_id`, `spiffe_authorized` |
| `onUiComponentDelivery` | After the audit pack is sealed | `quote_id`, `lifecycle_state`, `citations` (URI to evidence record), `payload` (A2UI `Tabs` schema) |
| `onWorkflowComplete` | Last frame on success | `quote_id`, `lifecycle_state`, `decision`, `audit_id` |
| `onWorkflowError` | Last frame on failure | `quote_id`, `lifecycle_state` (`FAILED_QUARANTINED`), `error_type`, `message` |

A successful run sends 12 frames: one thought, seven delegations, two tool calls, one UI delivery, and one completion. Excerpt from a referral run:

```text
data: {"jsonrpc":"2.0","method":"onAgentThought","params":{"author":"SupervisorAgentCore","quote_id":"QTE-C7B58576","message":"Orchestrating neuro-symbolic workflow for submission QTE-C7B58576 (gs://chayan-genai-bb-underwriting-submissions/submission.pdf)."}}

data: {"jsonrpc":"2.0","method":"onAgentDelegation","params":{"author":"SupervisorAgentCore","target":"IntakeClearanceAgent","quote_id":"QTE-C7B58576","message":"Extracting grounded entities via Document AI & registering quote."}}

data: {"jsonrpc":"2.0","method":"onToolCall","params":{"author":"IntakeClearanceAgent","tool":"DocumentAI.ProcessDocument + BigQuery.RegisterQuote","quote_id":"QTE-C7B58576","spiffe_authorized":true}}

data: {"jsonrpc":"2.0","method":"onWorkflowComplete","params":{"author":"SupervisorAgentCore","quote_id":"QTE-C7B58576","lifecycle_state":"REFERRAL_QUEUE","decision":"REFERRAL","audit_id":"AUDIT-9651C8F1"}}
```

<details>
<summary>Structure of the <code>onUiComponentDelivery</code> payload</summary>

```json
{
  "author": "SupervisorAgentCore",
  "ui_specification": "0.9",
  "quote_id": "QTE-C7B58576",
  "lifecycle_state": "REFERRAL_QUEUE",
  "citations": {
    "docai://QTE-C7B58576/page/1/business_name": {
      "citation_uri": "docai://QTE-C7B58576/page/1/business_name",
      "source_type": "DOC_AI",
      "label": "business_name",
      "value": "Acme Corp Logistics",
      "metadata": {"page": 1, "bounding_box": {"x": 100, "y": 150}, "confidence": 0.98}
    }
  },
  "payload": {
    "type": "Tabs",
    "id": "agent_execution_summary_tabs",
    "quote_id": "QTE-C7B58576",
    "lifecycle_state": "REFERRAL_QUEUE",
    "decision": "REFERRAL",
    "risk_score": 71.0,
    "adjusted_premium": 7500.0,
    "components": [
      {"title": "Risk Summary", "type": "Card", "content": "...", "assertions": [], "appetite_decision": "REFERRAL", "appetite_reasons": []},
      {"title": "Pricing & Factors", "type": "Table", "headers": ["Factor", "Impact", "Rule ID", "Evidence Citation"], "rows": [["Roof Age > 20 Years", "$1,500.00", "RATE_RULE_012_ROOF_AGE_SURCHARGE", "apigee://QTE-C7B58576/v1/property#roof_age_years"]], "factors": [], "base_premium": 5000.0, "adjusted_premium": 7500.0, "risk_score": 71.0},
      {"title": "Quote Options", "type": "Table", "headers": ["Tier", "Deductible", "Annual Premium", "Rule ID"], "rows": [["Standard", "$1,000", "$7,500.00", "QUOTE_TIER_RULE_STD_100"]], "document_url": "gs://..."},
      {"title": "Audit Trail", "type": "Card", "content": "Audit ID: AUDIT-9651C8F1 | Engine: v1.4.2 | ...", "audit_id": "AUDIT-9651C8F1", "pack_digest": "..."}
    ]
  }
}
```

Lists and the citation map are abridged; a real frame includes every citation, assertion, factor, and tier.

</details>

### Rate a risk directly

`POST /api/rating/calculate` runs the Symbolic Rating Engine on its own, as specified for the isolated rating service in spec 02.

| Field | Required | Notes |
|---|---|---|
| `quote_id` | Yes | Any non-empty string |
| `extracted_entities` | Yes | JSON object (may be empty) |
| `enrichment_data` | Yes | `property_characteristics` and `loss_history` fields, each shaped `{"value": ...}`; missing fields count as zero |
| `appetite_decision` | No | `ELIGIBLE`, `REFERRAL`, or `INELIGIBLE`; affects the routing decision |
| `rule_version` | No | Defaults to `RATING_ENGINE_VERSION`. It is recorded in the result and digests, but only one rule set exists today, so it does not change which rules run. |

```bash
curl -X POST http://localhost:5000/api/rating/calculate \
  -H 'Content-Type: application/json' \
  -d '{
    "quote_id": "QTE-API-DEMO",
    "extracted_entities": {},
    "enrichment_data": {
      "property_characteristics": {
        "roof_age_years": {"value": 22},
        "construction_type": {"value": "Masonry Non-Combustible"}
      },
      "loss_history": {
        "claims_last_5_years": {"value": 1},
        "total_incurred": {"value": 15000}
      }
    },
    "appetite_decision": "REFERRAL"
  }'
```

Response (factor details abridged). Sending the same request again returns the same digests.

```json
{
  "status": "COMPLETED",
  "base_premium": 5000.0,
  "adjusted_premium": 7500.0,
  "risk_score": 71.0,
  "decision": "REFERRAL",
  "engine_version": "v1.4.2",
  "execution_trace": [
    "RATE_RULE_000_BASE_RATE",
    "RATE_RULE_012_ROOF_AGE_SURCHARGE",
    "RATE_RULE_025_CLAIMS_HISTORY_SURCHARGE"
  ],
  "factors": [
    {"description": "Roof Age > 20 Years", "impact": 1500.0, "rule_id": "RATE_RULE_012_ROOF_AGE_SURCHARGE", "citation_uri": "rule://rating/v1.4.2/RATE_RULE_012_ROOF_AGE_SURCHARGE"},
    {"description": "1 Claims in past 5 years", "impact": 1000.0, "rule_id": "RATE_RULE_025_CLAIMS_HISTORY_SURCHARGE", "citation_uri": "rule://rating/v1.4.2/RATE_RULE_025_CLAIMS_HISTORY_SURCHARGE"}
  ],
  "input_digest": "4bee25ea2c203a41da360b16324d7326850ae3b78f76a73f75765ebfe940bcb6",
  "output_digest": "b6271734568a9cbfe04ee6df1a4752253246466a055da53f670b7a9e3bd6f81c"
}
```

Returns HTTP 400 if a required field is missing or an input is negative or non-numeric.

### Record an underwriter decision

```bash
curl -X POST http://localhost:5000/api/quotes/QTE-C7B58576/decision \
  -H 'Content-Type: application/json' \
  -d '{
    "action": "APPROVE_BIND",
    "underwriter_id": "uw-lead-42",
    "rationale": "Roof inspection report received; risk acceptable.",
    "selected_tier": "Standard"
  }'
```

| Field | Required | Constraints |
|---|---|---|
| `action` | Yes | `APPROVE_BIND`, `REQUEST_INFO`, or `DECLINE` |
| `underwriter_id` | Yes | 1 to 128 characters |
| `rationale` | Yes | 5 to 2,000 characters |
| `selected_tier` | No | For example, `Standard` |

Returns the updated dossier (HTTP 200), or 400 for an invalid body, 404 for an unknown quote, or 409 if the transition isn't allowed from the current state.

### Export the audit pack

`GET /api/quotes/{quote_id}/audit` returns `{"status", "audit_id", "pack_digest", "pack_summary"}`, or HTTP 409 if the pack hasn't been generated yet. `pack_summary` contains:

| Field | Contents |
|---|---|
| `audit_id`, `quote_id`, `generated_at`, `source_uri` | Identity, timestamp, and the source document's URI |
| `intake_extraction_map` | Document AI fields with page and bounding-box citations |
| `appetite_evaluation` | Decision, reasons, and rule IDs |
| `enrichment_payload` | Apigee data with endpoint and JSON-path citations |
| `exposure_grounding_report` | Verified and blocked assertions, with reasons |
| `symbolic_engine_version`, `deterministic_rule_traces` | Engine version and the rules that fired |
| `rating_input_digest`, `rating_output_digest` | SHA-256 replay digests |
| `quote_proposal` | Quote tiers, or the decline notice |
| `security_tool_traces` | The agent gateway's authorization ledger |
| `underwriter_resolution` | The underwriter's decision, or `null` until one is made |
| `pack_digest` | SHA-256 seal |

The seal covers the decision record: quote ID, source URI, intake map, appetite evaluation, enrichment payload, engine version, rule traces, rating digests, quote proposal, and underwriter resolution. The audit ID, timestamp, grounding report, and authorization ledger are outside the seal, so re-sealing an unchanged decision yields the same digest.

### List and inspect quotes

`GET /api/quotes` returns `{"quotes": [...], "counts_by_state": {...}}`, newest first. Filter with `?state=REFERRAL_QUEUE` (any lifecycle state, case-insensitive) or `?session_id=...`. Each summary includes `quote_id`, `session_id`, `source_uri`, `state`, `business_name`, `adjusted_premium`, `risk_score`, `decision`, `audit_id`, `created_at`, `updated_at`, and `error_detail`.

`GET /api/quotes/{quote_id}` adds `intent`, `state_history`, `artifacts` (each stage's output), `citations`, and `memory_notes`.

## Configuration

All settings come from environment variables and are validated at startup. Invalid values, such as an unknown execution mode, a non-positive TTL, or a deprecated Gemini model, stop the app with a clear error.

| Variable | Default | Description |
|---|---|---|
| `UNDERWRITING_EXECUTION_MODE` | `local_sandbox` | `local_sandbox` or `gcp_production` (see [Execution modes](#execution-modes)) |
| `GOOGLE_CLOUD_PROJECT` | `chayan-genai-bb` | Google Cloud project ID |
| `GOOGLE_CLOUD_LOCATION` | `us-central1` | Region for Gemini on Vertex AI |
| `DOCAI_PROCESSOR_ID` | `underwriting-docai-extractor` | Document AI processor ID (the ID alone, not the full resource path) |
| `DOCAI_LOCATION` | `us` | Reserved. Not yet wired: the extractor currently always uses `us`. |
| `BQ_DATASET` | `quote_lifecycle_db` | BigQuery dataset; quotes are written to its `quotes` table |
| `SUBMISSIONS_BUCKET` | `<project>-underwriting-submissions` | Bucket used for default submission URIs |
| `QUOTES_BUCKET` | `<project>-underwriting-quotes` | Bucket used in proposal and decline-notice URIs |
| `APIGEE_ENDPOINT` | `https://api.apigee.example.com/enrichment` | Enrichment endpoint, called with `POST` |
| `GEMINI_MODEL` | `gemini-4-hydrogen` | Model for the risk summary. `gemini-1.5*`, `gemini-2.0*`, and `gemini-2.5*` are rejected. |
| `RATING_ENGINE_VERSION` | `v1.4.2` | Version label recorded on rating results |
| `SPIFFE_TRUST_DOMAIN` | `underwriting.internal` | Trust domain used in agent SPIFFE IDs |
| `AGENT_TOKEN_TTL_SECONDS` | `300` | Agent token lifetime; must be positive |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5000,http://127.0.0.1:5000` | Comma-separated origins allowed to call `/api/*` |
| `HOST` | `0.0.0.0` | Bind address. Use `127.0.0.1` to keep the development server local. |
| `PORT` | `5000` | Listen port |

## Execution modes

| Capability | `local_sandbox` (default) | `gcp_production` |
|---|---|---|
| Document extraction | `SandboxDocumentExtractor`: three built-in submissions | `GcpDocumentAiExtractor`: Document AI `process_document` on the `gs://` PDF |
| Quote registration | `SandboxQuoteRepository`: in memory | `BigQueryQuoteRepository`: `insert_rows_json` into `<dataset>.quotes` |
| Enrichment | `SandboxEnrichmentClient`: deterministic property and loss profiles | `ApigeeHttpEnrichmentClient`: `POST` to `APIGEE_ENDPOINT` with a 10-second timeout |
| Risk summary | `DeterministicGroundedSynthesizer`: builds cited assertions from the evidence | `GeminiInteractionsModelAdapter`: `client.interactions.create` with a JSON-schema `response_format` |
| Credentials | None | Application Default Credentials |

The rating engine, Grounding Gateway, agent gateway, and lifecycle store behave identically in both modes.

To run against Google Cloud:

```bash
gcloud auth application-default login
export UNDERWRITING_EXECUTION_MODE=gcp_production
export GOOGLE_CLOUD_PROJECT=your-project-id
export GOOGLE_CLOUD_LOCATION=us-central1
export DOCAI_PROCESSOR_ID=your-processor-id
export APIGEE_ENDPOINT=https://your-apigee-host/enrichment
python -m backend.app
```

> [!WARNING]
> The GCP adapters have not been run against live services yet. Only the Gemini adapter has a unit test (with a mocked client). Expect integration work, in particular:
>
> - **Document AI** must return entities typed `BUSINESS_NAME`, `PROPERTY_ADDRESS`, `REVENUE`, and `OCCUPANCY_TYPE`, which typically means a Custom Extractor trained on your submission forms. A general-purpose Form Parser won't produce these types.
> - **Apigee** must return the enrichment shape shown below.
> - **BigQuery** must have a `quotes` table in `BQ_DATASET` (the Terraform in `infra/` creates one).

<details>
<summary>Apigee request and response contract</summary>

The client sends:

```json
{"quote_id": "QTE-C7B58576", "extracted_data": {"business_name": {"value": "Acme Corp Logistics", "grounding_trace": {"...": "..."}}}}
```

and expects a response shaped like this. Each field needs a `value`; the agent adds a `json_path` and a `citation_uri` to each `grounding_trace` if they are missing.

```json
{
  "property_characteristics": {
    "year_built": {"value": 1995, "grounding_trace": {"source": "APIGEE_PROPERTY_DB", "endpoint": "/v1/property"}},
    "roof_age_years": {"value": 22, "grounding_trace": {"source": "APIGEE_PROPERTY_DB", "endpoint": "/v1/property"}},
    "construction_type": {"value": "Masonry Non-Combustible", "grounding_trace": {"source": "APIGEE_PROPERTY_DB", "endpoint": "/v1/property"}}
  },
  "loss_history": {
    "claims_last_5_years": {"value": 1, "grounding_trace": {"source": "APIGEE_CLAIMS_DB", "endpoint": "/v1/claims"}},
    "total_incurred": {"value": 15000, "grounding_trace": {"source": "APIGEE_CLAIMS_DB", "endpoint": "/v1/claims"}}
  }
}
```

</details>

## Project structure

```text
.
├── backend/
│   ├── app.py                  # Flask app factory: REST and SSE endpoints
│   ├── orchestrator.py         # Supervisor: runs the seven stages and emits SSE frames
│   ├── agents/
│   │   ├── intake.py           # 1 Intake and Clearance (Document AI, BigQuery)
│   │   ├── appetite.py         # 2 Appetite and Eligibility rules
│   │   ├── enrichment.py       # 3 Data Enrichment (Apigee)
│   │   ├── rating_engine.py    # 4 Symbolic Rating Engine (no model calls)
│   │   ├── exposure.py         # 5 Exposure and Risk Summary (Gemini plus grounding)
│   │   ├── quote_gen.py        # 6 Quote Generation
│   │   └── audit.py            # 7 Audit and Compliance
│   ├── grounding.py            # Citation Registry and Grounding Gateway
│   ├── security.py             # Agent identity tokens and Agent Gateway
│   ├── memory.py               # Epistemic Memory and lifecycle state machine
│   ├── metrics.py              # Operational metrics
│   ├── models.py               # Pydantic schemas, states, hashing, money rounding
│   ├── ports.py                # Interfaces for external systems
│   ├── adapters.py             # Sandbox and GCP implementations of the ports
│   ├── config.py               # Environment-driven settings
│   ├── compat.py               # a2a type alignment and ADK callback contract
│   └── requirements.txt
├── frontend/
│   ├── templates/index.html    # Workbench layout
│   └── static/
│       ├── js/app.js           # SSE client, component factory, evidence drill-down, referral console
│       └── css/style.css
├── infra/                      # Terraform: main.tf, variables.tf, outputs.tf
├── tests/                      # pytest suite
├── specs/                      # Design specifications 00–07
├── prompts/                    # Mission brief, architecture patterns, engineering protocols
├── multiagent_architecture.jpeg  # Reference architecture diagram
└── pyproject.toml              # Project metadata and pytest configuration
```

## Testing

```bash
pytest                                      # full suite
pytest tests/test_grounding_and_security.py -v
pytest -k "fuzz or concurrent"              # property test and concurrency stress test
```

| File | Tests | What it covers |
|---|---|---|
| `tests/test_intake_agent.py` | 7 | Document AI field normalization and citation URIs; rejection of five malformed `gs://` URIs; gateway ledger entries for intake tool calls |
| `tests/test_rating_and_agents.py` | 6 | Rating determinism and digest stability; exact-cent tier math; no tiers for declines; a 200-case seeded property test (score bounds, premium floor, cent precision, premium increases with each added claim); rejection of negative inputs; every appetite branch |
| `tests/test_grounding_and_security.py` | 8 | The grounding gate accepts cited claims and blocks uncited, unknown-URI, and altered-number claims; runtime mode drops a hallucinated claim but keeps valid ones; the Gemini Interactions API call shape; token scope limits, expiry, tampering, and cross-quote replay; the ADK callback signature check |
| `tests/test_backend.py` | 8 | SSE and JSON-RPC compliance and security headers; STP, referral, and decline runs end to end, including audit pack contents; referral approval, audit re-sealing, and 409 on a post-bind change; an injected Apigee outage quarantines the quote; health, readiness, and rating endpoints and their 400 guards; 24 concurrent workflows on 8 threads |
| `tests/test_code_health_and_infra.py` | 4 | The rating engine imports no model or network modules (checked by parsing its AST); no legacy Gemini APIs or models in the backend; no `innerHTML` in the frontend JavaScript; Terraform declares the required resources and hardening settings (text checks only) |

All tests run offline without credentials, in under a second. Live cloud integration, browser UI behavior, and `terraform validate` are not covered by the suite.

## Deploying to Google Cloud

### What Terraform provisions

| Service | Resources in `infra/main.tf` |
|---|---|
| Cloud Storage | Submissions and quotes buckets: versioned, uniform bucket-level access, public access prevention enforced |
| Document AI | One processor (`FORM_PARSER_PROCESSOR` as a placeholder type) |
| BigQuery | `quote_lifecycle_db` dataset with day-partitioned `quotes` and `audit_packs` tables |
| Apigee | Organization with the Cloud runtime |
| Looker | Looker (Google Cloud core) instance for the semantic layer and dashboards |
| GKE | Autopilot cluster for background agent workloads |
| Agent Identity | Workload Identity Pool, plus dedicated service accounts for the orchestrator, rating engine, and gateway |
| Agent Gateway | Envoy container on Cloud Run with internal-only ingress |
| Cloud Run | `supervisor-orchestrator` (internal load balancer ingress by default) and `symbolic-rating-engine` (internal only, with no data or model permissions) |

Terraform also enables the required APIs and grants IAM at the resource level: bucket-scoped object read and create, dataset-scoped BigQuery editing, Document AI and Vertex AI use for the orchestrator, and `run.invoker` only along the orchestrator → gateway → rating engine path.

**Key variables** (see `infra/variables.tf`): `project_id`, `region`, `docai_location`, `environment` (`dev`, `staging`, or `prod`), `orchestrator_image`, `rating_engine_image`, `envoy_gateway_image`, `looker_oauth_client_id` and `looker_oauth_client_secret` (sensitive), `enable_deletion_protection` (default `true`), `force_destroy_buckets` (default `false`), and `orchestrator_ingress`.

**Outputs:** bucket names, Document AI processor ID, BigQuery dataset ID, the three Cloud Run service URIs, and the workload identity pool name.

### Apply

```bash
cd infra
terraform init
terraform validate
terraform plan  -var="project_id=your-project-id" -var="environment=dev"
terraform apply -var="project_id=your-project-id" -var="environment=dev"
```

> [!IMPORTANT]
> Check these before applying:
>
> - **Container images.** The repository doesn't include a Dockerfile yet. Build and push images for the orchestrator and the rating engine, then set `orchestrator_image` and `rating_engine_image`. The defaults point to `us-docker.pkg.dev/<project>/underwriting/...:latest`.
> - **Serving.** `python -m backend.app` uses Flask's development server. In a container, run a WSGI server that supports streaming responses, for example `gunicorn --threads 8 -b 0.0.0.0:$PORT backend.app:app`. gunicorn isn't in `requirements.txt` yet.
> - **Document AI wiring.** Terraform passes the processor's full resource ID as `DOCAI_PROCESSOR_ID`, but the backend expects the bare processor ID. Adjust one side before deploying.
> - **Looker** needs real OAuth client credentials; the defaults are placeholders.
> - **Apigee** requires a service networking (VPC peering) connection on the authorized network (`default`).
> - **Envoy** runs without a bootstrap configuration. Add one that enforces your tool authorization policy.
> - **Ingress.** With the default internal load balancer ingress, the orchestrator isn't reachable from the internet until you add a load balancer, which this configuration doesn't define.
> - **Validation.** This configuration hasn't been through `terraform validate` or `plan` in CI yet.

## Observability

`GET /api/metrics` returns:

| Field | Contents |
|---|---|
| `workflows` | `started`, `completed`, `failed`, `failure_rate`, and `outcomes` counted by final state |
| `grounding_slo` | Total verified and blocked assertions |
| `stage_latencies_ms` | Per agent: `invocations`, `errors`, `avg_ms`, `max_ms`, `total_ms` |
| `quotes_by_state` | Number of quotes in each lifecycle state |
| `gateway_authorized_calls`, `gateway_denied_calls` | Agent gateway decision counts |

Metrics are kept in process memory and reset when the server restarts.

## Extending the system

- **Add a pricing rule.** Add it to `SymbolicRatingEngine.calculate_premium_typed` with a new `RATE_RULE_*` ID and a `RatingFactor` that carries the input's citation URI, then change `RATING_ENGINE_VERSION` and add a test. The rule is registered as citable evidence (`rule://rating/<version>/<rule_id>`) automatically.
- **Add a tool call.** Add the scope to `DEFAULT_AGENT_CAPABILITY_MATRIX` in `backend/security.py` and wrap the call in `AgentGatewayProxy.authorize_and_execute`.
- **Inject custom agents with the gateway.** Agents enforce authorization only when constructed with a `gateway`. The orchestrator passes its gateway to every agent it creates, so pass the same one to any agent you inject.
- **Integrate an external system.** Define a `Protocol` in `backend/ports.py`, add sandbox and GCP implementations in `backend/adapters.py`, and select between them by `ExecutionMode` in the agent's constructor.
- **Add model-generated output.** Have the model return cited assertions and pass them through `GroundingGateway.validate_assertions` with the quote's `CitationRegistry`. Never show unvalidated model text.
- **Hook into stage execution.** Pass `before_agent_callbacks` or `after_agent_callbacks` to `SupervisorOrchestratorEngine`. Each callback must accept the keyword argument `callback_context`; signatures are checked at construction.

Keep `backend/agents/rating_engine.py` free of model and network imports; `tests/test_code_health_and_infra.py` fails if it isn't.

## Known limitations

- **State lives in process memory.** Quotes, audit packs, metrics, and the authorization ledger are lost on restart and aren't shared between instances. Run a single instance, or back the memory store with a database before scaling out. (The Terraform currently allows up to 50 orchestrator instances.)
- **No user authentication.** API endpoints are open, and the underwriter's identity comes from the request body.
- **Agent identity is simulated.** Tokens are signed with a random per-process key and verified in-process. There are no SPIRE-issued SVIDs or Envoy enforcement yet.
- **The GCP adapters are unproven** against live services, and Document AI needs a processor that emits the expected entity types.
- **Not wired yet:** rendering and uploading quote proposal PDFs (only the target URI is produced), writing audit packs to the BigQuery `audit_packs` table, the `DOCAI_LOCATION` setting, and the LLM-as-a-judge groundedness evaluation from spec 06.
- **The rules are illustrative.** There is one rule set (`v1.4.2`) with five pricing rules and keyword-based appetite rules, and `rule_version` is a label that doesn't select rules. Missing enrichment fields count as zero instead of forcing a referral.
- **The pipeline is fixed.** The supervisor runs the stages in a set order and doesn't plan from the prompt; in sandbox mode, the prompt only selects the scenario.
- **No document upload in the UI.** Runs start from a prompt or a `gs://` URI.
- **Tooling gaps:** no Dockerfile, CI pipeline, type checking, or linting is configured, and the Terraform hasn't been validated in CI.
- **Parts of the reference architecture aren't built yet:** sanctions screening, loss triangles, COPE and PML modeling, and Duck Creek PAS binding. See [Reference architecture](#reference-architecture).

## Specifications and design docs

| Document | Topic |
|---|---|
| [00 Master Specification](specs/00_MASTER_SPECIFICATION.md) | Goals, core tenets, definition of done |
| [01 Subagent Roster and Workflow](specs/01_SUBAGENT_ROSTER_AND_WORKFLOW.md) | Agents and execution path |
| [02 Neuro-Symbolic Rating Engine](specs/02_NEURO_SYMBOLIC_RATING_ENGINE.md) | The zero-LLM pricing contract |
| [03 Mechanical Grounding](specs/03_MECHANICAL_GROUNDING_AND_HALLUCINATION_ELIMINATION.md) | Evidence binding, the grounding gateway, and the audit pack |
| [04 GCP Services and Security Topology](specs/04_GCP_SERVICES_AND_SECURITY_TOPOLOGY.md) | Service map and the identity and gateway flow |
| [05 A2UI Workbench and Streaming](specs/05_A2UI_EXPLAINABLE_WORKBENCH_AND_STREAMING.md) | Workbench components and SSE streaming |
| [06 Testing, Evaluation, and Compliance](specs/06_TESTING_EVALUATION_AND_COMPLIANCE_RUNBOOK.md) | Test strategy and groundedness gates |
| [07 ADK and A2UI Compatibility](specs/07_ADK_A2UI_API_ALIGNMENT_AND_COMPATIBILITY_NOTE.md) | Runtime stabilization and callback binding |

The `prompts/` folder holds the material used to author the specs and code:

| File | Contents |
|---|---|
| [underwriting_master_prompt.md](prompts/underwriting_master_prompt.md) | Mission brief: requirements R1 to R5, required services, and done criteria |
| [architecture.md](prompts/architecture.md) | Reference platform patterns: supervisor, reactive SSE controller, dynamic component factory |
| [orchestration.md](prompts/orchestration.md) | Fractal Chain of Thought hub-and-spoke orchestrator prompt, written for a lending and credit underwriting variant |
| [FCot2.md](prompts/FCot2.md) | Fractal Chain of Thought 2.0 reasoning protocol |
| [sequential_multi_agent_development_guide.md](prompts/sequential_multi_agent_development_guide.md) | ADK, A2UI, and Memory Bank integration playbook |
| [GEMINI.md](prompts/GEMINI.md) | Contract-first engineering protocol and quality gates for AI-assisted development |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Address already in use` on port 5000 (macOS) | AirPlay Receiver uses port 5000. Run `PORT=5050 python -m backend.app`, or turn off AirPlay Receiver in System Settings. |
| `DeprecationWarning: '_UnionGenericAlias' is deprecated` during tests | Raised inside the `google-genai` package on Python 3.14. It's harmless. |
| `ValueError: Model 'gemini-2.5-pro' is deprecated` at startup | Set `GEMINI_MODEL` to a current model such as `gemini-4-hydrogen`. |
| The stream ends with `onWorkflowError` | The quote is in `FAILED_QUARANTINED`, and `GET /api/quotes/{quote_id}` shows `error_detail`. In GCP mode, the usual causes are missing Application Default Credentials or a misconfigured processor or endpoint. |
| HTTP 409 from the decision endpoint | The action isn't allowed from the quote's current state. See [Quote lifecycle](#quote-lifecycle). |
