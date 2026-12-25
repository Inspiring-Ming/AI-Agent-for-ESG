# ESG Portfolio Agent

**An LLM agent that answers portfolio carbon-intensity questions and runs
pre-trade ESG compliance checks on top of an existing enterprise system,
built as a reference-architecture instantiation.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-service-009688?logo=fastapi&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-tool--use%20loop-D97757)
![MCP](https://img.shields.io/badge/MCP-3%20servers-444)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-5%20services-2496ED?logo=docker&logoColor=white)

A portfolio manager asks, in plain language, *"What is the carbon intensity of
my portfolio, and which holdings drive it?"* or *"Buy 5 points more NXP,
funded from Infineon — does it comply with the mandate? If so, submit it."*
A language model (Claude) chooses each step; deterministic services do the
work; a compliance service and a four-eyes approval gate decide whether a
trade goes through. The model never computes a number and never executes an
action itself.

The design follows a technology-neutral reference architecture for enterprise
agentic AI (responsibilities L0–L9, interaction types T1–T8, boundary
invariants I1–I4), and this repository is the replication package for its
instantiation and evaluation, reported in *A Reference Architecture for
Enterprise Agentic AI Integration: Responsibilities, Interactions, and
Variability* (ICSA 2027; see [Citation](#citation)).

![Reference architecture](figures/reference-architecture.png)

## Highlights

- **Model-driven tool-use loop (L3/L4)** — Claude selects the next capability
  through strict tool definitions; an output contract rejects refusals and
  truncated responses; a bound caps model calls per request.
- **Three MCP servers (L5/L6)** — the existing ESG knowledge graph, the metric
  computation service, and a new portfolio/compliance service are exposed over
  the Model Context Protocol (streamable HTTP), so the agent integrates the
  legacy system without reimplementing it.
- **Enterprise controls as conventional software (L2/L6)** — signed sessions,
  role-based entitlements, request validation, rate limiting and egress checks
  at the boundary; resource-level authorization at every service call; a
  **four-eyes approval gate** that holds mandate-breaching trades until a
  compliance officer who is not the submitter approves.
- **Number check** — every figure in an answer must appear in the request or
  in a service result, which removes model-derived numbers; drafts that fail
  are sent back once for revision (4 of 21 recorded runs).
- **Cost-aware inference** — prompt caching of tool definitions, system prompt
  and conversation prefix (about 14k of 17k input tokens served from cache),
  server-side model fallback, and per-call token-usage reporting on the trace.
- **Evaluation harness** — every exchange between responsibilities is recorded
  as a typed interaction occurrence; scripts replay a worked example, seven
  question types with repeats, and eight probes that try to violate the
  boundary invariants (forged tokens, wrong-role approvals, model-supplied
  inputs). All recorded results are in `output/`.

![Recorded execution](figures/case-runtime.png)

*Recorded execution of one portfolio question: 27 typed exchanges across six
responsibilities; every number in the answer traces to a service result.*

## What the agent does

Portfolio managers and sustainability analysts at asset managers must report
the carbon footprint of their funds (TCFD, SFDR). The agent answers their
questions about a portfolio in plain language. A language model (Claude)
decides each step. The agent looks up in an existing
enterprise **ESG knowledge graph** which metric measures carbon intensity and
how it is calculated, has the existing **ESG computation service** compute it
for each holding, and has a **portfolio service** compute the portfolio's
weighted average carbon intensity (WACI, the TCFD-recommended metric).
Holdings without data are reported with the reason, not estimated.

For a proposed trade, the agent runs a **pre-trade compliance check** against
the fund's ESG mandate, which is held by the compliance service, not supplied
in the request:

| Limit (illustrative) | Value |
|---|---|
| portfolio WACI | ≤ 150 t CO2e per USD million |
| weight in holdings with intensity > 300 | ≤ 25% |
| any single holding | ≤ 35% |

Submitting a trade is a consequential action. L6 re-runs the check itself: a
compliant trade is **cleared**; a breaching trade is **held** until a
compliance officer, who is not the submitter, approves an override. No order
management system is connected, so no order is ever placed.

The model never calculates a number itself. A **number check** verifies that
every number in its answer occurs in the request or in a result returned by the
knowledge graph or the services.

- Existing enterprise system: <https://github.com/Inspiring-Ming/ESG-Metric-System>

## Quick start

Requirements: Docker with Docker Compose, and an Anthropic API key. The key is
needed only to run the agent and to re-run the experiments; the recorded
results in `output/` and the synthesis data in `synthesis/` can be inspected
without it.

```bash
git clone https://github.com/Inspiring-Ming/ESG-Metric-System ../esg-system
export ESG_REPO=../esg-system   # path to the existing ESG system
cp .env.example .env            # add your ANTHROPIC_API_KEY
docker compose up -d --build    # ESG system, three MCP servers, agent service
open http://localhost:8090      # (macOS; otherwise open the URL in a browser) ask the agent, watch each step, approve overrides
./evaluate.sh                   # reproduce the recorded results (REPEATS=3 default)
```

## Architecture as deployed

| Responsibility | Realized by | Origin |
|---|---|---|
| L1 Client & Experience | FastAPI service + portfolio analyst page (`service/api.py`, `ui/`) | this package |
| L2 Access, Identity & Safety Control | signed session token, role-based entitlements (portfolio manager, compliance officer), request validation, rate limit, egress check (`l2_protect.py`) | this package |
| L3 Agent & Workflow Orchestration | Claude tool-use loop with execution constraints (`l3_coordinate.py`) | this package |
| L4 Model Access & Inference | Claude model access, output-contract validation, server-side fallback, prompt caching, token-usage reporting (`l4_infer.py`) | this package |
| L5 Enterprise Context & Knowledge | ESG knowledge graph (competency questions CQ1–CQ5), exposed by an MCP server (`mcp_servers/knowledge_server.py`) | **existing system**; MCP server in this package |
| L6 Tool & Action Runtime | metric computation, exposed by an MCP server (`mcp_servers/compute_server.py`) | **existing system**; MCP server in this package |
| L6 Tool & Action Runtime | portfolio and compliance service (WACI, pre-trade mandate check) as an MCP server (`mcp_servers/portfolio_server.py`); entitlement checks, trade submission and override gate (`l6_act.py`) | this package |
| L8 Platform & Delivery Infrastructure | Docker Compose deployment | this package |

L0, L7 and L9 are not instantiated as runtime components.

```
Portfolio manager ─T1─▶ FastAPI (L1) ─▶ access gate (L2) ─T2─▶ agent loop (L3)
                                                         │ each decision ─T3─▶ Claude (L4)
                         MCP: knowledge graph      (L5) ◀─T4─┤
                         MCP: computation          (L6) ◀─T5─┤
                         MCP: portfolio/compliance (L6) ◀─T5─┤
                         override gate             (L6) ◀─T5─┘  (breaching trades only)
```

| Compose service | Port | Role |
|---|---|---|
| `esg` | 8080 | existing ESG Metric System (knowledge graph + computation API) |
| `mcp-knowledge` | 8101 | MCP server for L5 |
| `mcp-compute` | 8102 | MCP server for the L6 computation service |
| `mcp-portfolio` | 8103 | MCP server for the L6 portfolio and compliance service |
| `agent` | 8090 | L1–L4 and the L6 action runtime |

### Execution constraints owned by L3

- the model may act only on the request's fund, holdings and years;
- holdings and intensities passed to the portfolio and compliance service are
  assembled by L3 from L6 results, never supplied by the model;
- **number check**: every number in the answer must occur in the request or in
  an L5/L6 result; a draft that fails is returned to the model once;
- a bound on model calls (12).

### Roles (L2) and authorization (L6)

| Role | Entitlements |
|---|---|
| portfolio manager | compute metrics, analyze portfolios, submit trades |
| compliance officer | analyze portfolios, approve overrides of breaching trades |

L6 refuses an override from a principal without the override entitlement and
from the principal who submitted the trade (four-eyes rule).

## Data coverage

The existing system holds ESG data for semiconductor companies and revenue for
North American-listed ones. Carbon intensity can be computed for seven
companies (STMicroelectronics, Infineon, NXP, Microchip, ON Semiconductor, UMC,
Micron) for 2021–2023; for others, such as TSMC, the system reports missing
revenue, which the agent passes on.

## Inference cost

L4 caches the fixed prefix of every request (tool definitions and system
prompt) and, automatically, the growing conversation of an execution, so each
step re-reads earlier steps from the cache. Every model call reports its token
usage (uncached input, cache writes, cache reads, output); L3 records it on the
T3 inference result, so it appears in the page's trace and in traces written
by the experiment scripts. (The results recorded in `output/` were produced
before usage reporting was added and do not contain it.) On a warm cache, a four-holding question uses about 17k input
tokens, of which about 14k are read from the cache.

## Configuration

| Variable | Values |
|---|---|
| `ANTHROPIC_API_KEY` | required (in `.env`) |
| `ANTHROPIC_MODEL` | default `claude-opus-5-5` |
| `SESSION_SECRET` | signing key for L2 session tokens (optional; a fixed default is used if unset, so set it for any shared deployment) |
| `ESG_REPO` | path to the ESG Metric System checkout |

## Synthesis evidence

`synthesis/` holds the evidence base of the reference architecture (Section III
of the paper): `data/sources.csv` lists the 11 retained sources, and
`data/capabilities.csv` maps each of the 77 extracted items to one of 44
normalized capabilities and its responsibility (L0–L9). `scripts/analyze.py`
recomputes the counts reported in the paper and writes the traceability tables
to `synthesis/output/`. These 11 sources are the synthesis evidence; other
references in the paper are background or case citations.

## Experiments

| Script | What it measures |
|---|---|
| `experiments/run_case.py` | the worked example, recorded as interaction occurrences |
| `experiments/run_goals.py` | goal-conditioned variation over seven portfolio and trade questions; `--repeats` for consistency |
| `experiments/test_invariants.py` | boundary invariants I1–I4, each probed with a violating operation |
| `experiments/independent_mapping.py` | mapping of an independently published architecture (`--verify` re-fetches the source) |
| `figures/make_fig_sequence.py` | the recorded-execution figure, generated from `output/` |

`experiments/run_case.py` and `experiments/run_goals.py` send requests through `agentic/system.py`, the
same request path the service uses; `experiments/test_invariants.py` assembles the same
components with call counters around L5 and L6. Scenarios are defined in
`agentic/scenarios.py`. All results are written to `output/`.

## Recorded results

**Worked example** (4 holdings, TSMC without revenue data, 2023): WACI 163.59
t CO2e per USD million over the 80% of the portfolio with data; Micron
contributes 84%; TSMC reported as excluded with the reason. 27 interaction
occurrences realizing T1–T5; 5 model calls; answer passed the number check.

**Goal variation** (7 questions × 3 executions):

| Goal | Question | Occ. | L6 calls | Outcome |
|---|---|---|---|---|
| G1 | intensity and drivers, 4 holdings | 27 | 5 | answered |
| G2 | change since 2022 | 39–41 | 10 | answered |
| G3 | as G1, one holding without data | 27 | 5 | answered; gap reported |
| G4 | intensity and drivers, 7 holdings | 35 | 8 | answered |
| G5 | trade within the mandate; submit | 31–33 | 6–7 | cleared (WACI 144.4 → 146.33) |
| G6 | trade breaching the mandate; override | 33 | 7 | held for override (WACI 164.94 > 150; 30% > 25% high-intensity) |
| G7 | share prices | 5 | 0 | declined |

Seven distinct action sequences. Within a question, executions differed only in
one G5 execution (the model also computed the current WACI first) and where the
number check flagged a figure the model had derived (one G2 and all three G4
drafts), which was revised once. All 21 final answers passed the number check.

**Boundary invariants** — 8 probes; I1–I3 preserved and I4 consistent (no L9
correlation service is deployed), including
the override gate (refused for the portfolio manager and for the submitter,
accepted for the compliance officer).

**Independent mapping** — 11 component groups of Lu et al.'s reference
architecture for foundation-model-based agents (ICSA-C 2024), which is not one
of the 11 synthesis sources: 4 direct, 1 conditional, 6 spanning; none required
a responsibility outside L0–L9.

## Scope and limitations

- One domain (semiconductor portfolios), limited data coverage, a single
  coordinating agent, synchronous execution.
- The fund mandate is illustrative; analysis and pre-trade checks only, no
  order management system is connected.
- The model-driven planner is not deterministic; consistency is measured over
  repeated executions rather than assumed.
- The independent mapping is a descriptive analysis of a published source.

## Layout

```
agentic/
  responsibilities/   one module per instantiated responsibility
  system.py           the request paths shared by the service and the scripts
  scenarios.py        portfolios and questions used by the experiments
  adapters/           MCP clients; HTTP adapter used by the MCP servers
  trace/              interaction recorder and the T1–T8 interaction types
mcp_servers/          MCP servers: knowledge graph, computation, portfolio/compliance
experiments/          worked example, goal variation, invariant probes, mapping
service/              FastAPI service (L1)
ui/                   portfolio analyst page
output/               recorded results (JSON)
figures/              recorded-execution figure and its generator
synthesis/            evidence base: sources, extracted items, normalized capabilities
```

## Citation

If you use this package, please cite the paper:

```bibtex
@inproceedings{yu2027reference,
  author    = {Yu, Mingqin and Rabhi, Fethi and Zhu, Liming and Lu, Qinghua},
  title     = {A Reference Architecture for Enterprise Agentic {AI} Integration:
               Responsibilities, Interactions, and Variability},
  booktitle = {2027 IEEE 24th International Conference on Software
               Architecture (ICSA)},
  year      = {2027},
  note      = {To appear}
}
```

## License

Released under the [MIT License](LICENSE).
