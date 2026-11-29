# airsstack

**Open-source infrastructure for agentic software engineering.**

## Overview

airsstack provides open-source infrastructure for **agentic software engineering**: a development practice in which AI agents execute work at each lifecycle stage — specification, planning, implementation, verification, operation — while humans define intent, approve decisions, and review results.

The operating model is the **agentic software factory**: every stage above runs inside enforced boundaries, so agents act only within explicitly declared and granted access. airsstack builds the factory floor — the sandbox foundation, the setup and build tooling, and the provider SDKs — rather than another agent framework.

## Problem

Existing agent frameworks orchestrate effectively and isolate poorly: a tool call can typically access any resource available to its process, including files, network, and credentials. Neither the agent nor its framework draws a boundary first. Isolation is the sharpest of several structural problems airsstack addresses as the foundational layer rather than an afterthought.

The stakes are concrete. For engineers, every agent step is a privileged operation whose blast radius stays invisible until damage is done — an unread file read, an unnoticed network call, a destructive command. For organizations, credentials and customer data sit inside the same reachable space, with no record of what was granted and what was refused.

```mermaid
flowchart TB
    subgraph AMB["Unbounded access: the default"]
        direction LR
        S1["agent step"] --> R1["files · network · credentials"]
    end
    subgraph BND["Declared access: the airsstack rule"]
        direction LR
        S2["agent step"] --> G2["declared grants"]
        G2 --> R2["permitted resources"]
        S2 -.->|refused, reason named| R3["everything else"]
    end
    style AMB fill:#5a2e2e,stroke:#c97575
    style BND fill:#2e4636,stroke:#7fb589
```

Isolation is the sharpest problem, not the only one. Three more shape the page below.

Brittle foundations. Most agentic tooling is written in Python or TypeScript: fast to write, failing at runtime. A misconfigured grant surfaces during an agent run instead of before it; long-running loops accumulate memory growth and latency spikes; the factory itself becomes the incident.

Tool lock-in. Every coding tool demands its setup in its own shape, so supporting several tools means maintaining several configurations that drift apart — while closed extension systems leave teams waiting on vendors for each new tool.

The slow safe path. Safety that costs minutes gets switched off: interpreter startup on every invocation, serial rebuilds, uncached reruns of expensive evaluations. The careful path becomes the avoided path.

```mermaid
flowchart TB
    subgraph PROB["Problems"]
        direction LR
        P1["unbounded access"]
        P2["brittle foundations"]
        P3["tool lock-in"]
        P4["the slow safe path"]
    end
    subgraph ANS["Answered below by"]
        direction LR
        A1["sandboxed execution"]
        A2["Rust core"]
        A3["packs + adapters"]
        A4["native performance"]
    end
    P1 --> A1
    P2 --> A2
    P3 --> A3
    P4 --> A4
    style PROB fill:#5a2e2e,stroke:#c97575
    style ANS fill:#2e4636,stroke:#7fb589
```

The rest of this page answers each in turn.

## Foundation: safe execution

A single access rule applies at every layer: a script, build, or agent receives only the resources it declared and was granted. All other access is refused, and each refusal identifies what was missing.

The design places boundaries before capabilities. Access is declared in committed configuration, granted explicitly, and enforced in Rust rather than by convention, so a boundary cannot be negotiated around. Every boundary is reviewable before execution (`plan` previews each operation) and auditable after it (`doctor` detects drift, refusals name the missing grant).

Diagram convention below: green is ready, amber is pre-release or mixed, dashed grey is planned.

### The ladder: language, runtime, OS

Confinement is layered because threats are layered. The language level ([airsl](https://github.com/airsstack/airsl), ready) confines scripts: fine-grained, in-process, cheap enough to run on every hook and build file. Its adversary is mistakes — the confused deputy. The runtime level (WASM, planned) confines modules: linear memory with deny-by-default capabilities, portable across machines, cheap to start. Its adversary is malice — the untrusted third-party extension, the thousand-trial optimizer run. The OS level (VM, planned) confines binaries: hardware-backed isolation for arbitrary toolchains, agent-driven shell, and built artifacts at the operate station. Its adversary is escape itself. Each rung costs some convenience; the access rule stays identical at every rung.

```mermaid
flowchart LR
    L["language · airsl<br/>confines scripts<br/>adversary: mistakes · ready"]
    W["runtime · WASM<br/>confines modules<br/>adversary: malice · planned"]
    V["OS · VM<br/>confines binaries<br/>adversary: escape · planned"]
    L --> W --> V
    style L fill:#2e4636,stroke:#7fb589
    style W fill:#3a3a3a,stroke:#888,stroke-dasharray: 4 4
    style V fill:#3a3a3a,stroke:#888,stroke-dasharray: 4 4
```

### Why Rust draws the boundary

Most agentic tooling is written in Python or TypeScript. airsstack takes a different path: the core is Rust, for three properties the sandbox depends on. Type safety makes illegal states unrepresentable — a misconfigured grant fails at compile time, not in production. Memory safety without a garbage collector removes both exploitable memory errors and stop-the-world pauses from hot paths such as parallel builds and cache lookups. Performance keeps the safe path the fast path: native binaries start instantly, so `plan` and `doctor` are run constantly instead of avoided. The underlying point is structural: a boundary enforced by the type system cannot be negotiated around by the thing it confines, while a sandbox written in the language it confines is convention. Python enters only as bindings that call inward — never as the layer that enforces.

```mermaid
flowchart TB
    subgraph PY["Convention: sandbox in the confined language"]
        direction LR
        P1["confined script"] -.->|escape via stdlib| P2["full process authority"]
    end
    subgraph RS["Structure: boundary in Rust"]
        direction LR
        R1["confined script"] --> R2["Rust boundary<br/>types + grants"]
        R2 --> R3["permitted resources"]
    end
    style PY fill:#5a2e2e,stroke:#c97575
    style RS fill:#2e4636,stroke:#7fb589
```

### Why Lua lives inside it

Scripting is where agents act most often — build files, hooks, extensions — so the guest language must be unable to exceed its grants. Shell inherits everything and fails open on quoting. Python and JavaScript ship escape kits as standard library. Lua ships almost nothing: a tiny core with no ambient authority, where everything a script can touch arrives from the host. `airsl` completes it with per-script capability grants, determinism guarantees, policy types, and extension manifests. The remaining objection is familiarity, answered by types, setup tooling, documentation, and migration skills — and by the fact that agents write most of it.

```mermaid
flowchart LR
    H["Rust host<br/>decides modules"] --> G["declared grants"]
    G --> L2["Lua script<br/>sees only grants"]
    L2 -.->|cannot name| E["anything ungranted"]
    style L2 fill:#2e4636,stroke:#7fb589
```

Rust draws the boundary, Lua lives inside it, and the ladder moves the boundary outward as threats grow.

### What stands on the foundation

```mermaid
flowchart TB
    subgraph F["Foundation: safe execution"]
        direction LR
        SL["airsl<br/>language sandbox<br/>ready"]
        DEEP["WASM · VM sandbox<br/>planned"]
    end
    AS["agentstacks 1.3<br/>ready"]
    BL["buildl 0.3.0<br/>ready"]
    SDK["airsdk-claude 0.1.0<br/>airsdk-openrouter 0.1.0"]
    CTL["airsstack CLI<br/>planned"]
    AS --> SL
    BL --> SL
    SDK --> SL
    CTL --> AS
    style SL fill:#2e4636,stroke:#7fb589
    style DEEP fill:#3a3a3a,stroke:#888,stroke-dasharray: 4 4
    style AS fill:#2e4636,stroke:#7fb589
    style BL fill:#2e4636,stroke:#7fb589
    style SDK fill:#4a3f2a,stroke:#c9a35c
    style CTL fill:#3a3a3a,stroke:#888,stroke-dasharray: 4 4
```

The table below shows what each layer delivers today.

## Principles

- **AI-first, not AI-only.** Each tool is operable by agents and directly by engineers. No agents-only workflows.
- **Sandboxed execution at every level.** Declared and granted access only; refusals identify the missing grant.
- **Written intent, gated stages.** Specifications, decisions, and plans are committed files. Execution proceeds through gated stages: intent, design, plan, execute.
- **Integration over competition.** No proprietary agent framework. Components are designed for use by existing frameworks (e.g., DSPy, LangGraph).
- **Open tools, sustainable services.** Tooling is Apache-2.0 with open formats. Hosting, team governance, and support may be offered commercially.

## Projects

| Project | Function | Status |
|---|---|---|
| [agentstacks](https://github.com/airsstack/agentstacks) | Project setup for agentic coding tools (Claude Code, OpenCode, Muse Code) from a single declared configuration. `plan` reports every pending file operation before `apply` performs it; `doctor` detects subsequent drift. Includes claudevs, a deterministic test engine for Claude Code configurations. Current release: 1.3. | Ready |
| [buildl](https://github.com/airsstack/buildl) | Sandboxed, deterministic build system. Build files are written in Lua, must declare required authority, and execute within the declared sandbox. Current release: 0.3.0, self-hosting. | Ready |
| [airsdk](https://github.com/airsstack/airsdk) | Thin, provider-specific Rust clients for external services, beginning with model providers. `airsdk-claude` 0.1.0 and `airsdk-openrouter` 0.1.0. No cross-provider abstraction; where a maintained Rust SDK exists, airsstack integrates with it. | Ready |
| [airsl](https://github.com/airsstack/airsl) | Embedded Lua runtime in Rust; the language-level enforcement point for the access rule. | Ready |
| airsstack | Command-line interface for the airsstack toolset: delegation to agentstacks and version-pinned tool installation. | Planned |

## Framework bridges: planned

Frameworks own orchestration, programs, and metrics. airsstack owns boundaries, reproducibility, and provenance. Each bridge is a thin adapter plus committed-file conventions — no framework code reimplemented, no maintained SDK rewrapped.

| Framework | What it owns | What the bridge adds |
|---|---|---|
| DSPy | Programs, signatures, instruction optimizers | Bounded trial and tool execution; committed programs and configs; cached deterministic runs |
| LangChain / LangGraph | Components, graph orchestration, checkpoints | Sandboxed tool nodes; SDK transport where none is maintained |
| DeepEval | Output metrics and eval criteria | Sandboxed suites with cache acceleration; committed, diffable results |

## Roadmap

Shipped:

- `agentstacks` 1.3 — multi-tool setup (`plan` previews, `apply` writes, `doctor` detects drift), frozen extension API, five official packs, claudevs test engine.
- `airsl` — language-level sandbox underneath `buildl` and `agentstacks` hooks.
- `buildl` 0.3.0 — sandboxed deterministic builds, published crates, self-hosting build, remote cache and execution.
- `airsdk-claude` 0.1.0 — thin Claude client with book.
- `airsdk-openrouter` 0.1.0 — moved in from `openrouter-rs`.
- `openrouter-rs` — superseded by the move; archival of the old repository pending.

In development:

- Sandboxing — WASM runtime level, then VM OS level.
- `airsstack` controller CLI — tool installation, agent handoff, stacks.
- Framework bridges — DSPy, LangChain/LangGraph, DeepEval conventions.
- Operate station — running supervised built artifacts inside boundaries.
- Knowledge base — management following Google's Open Knowledge Format (Markdown files with YAML frontmatter), with RAG and search; planned.

New tooling is added when operational need requires it and stays labeled planned until released.

## Built with airsstack

- [**AirsVault**](https://github.com/airsvault/airsvault): a note-taking app for technical founders, built with the airsstack methodology.

## How we build

We build airsstack with airsstack. Every change moves through the agentstacks `sdlc` pack: **intent → design → plan → execute**. Each stage is a committed file, gated on the one before it. The workflow follows Anthropic's AI-native SDLC playbook [1].

## Contact

- Engineers: select a project above, consult its README, and submit issues or discussions. Contributions are accepted under the DCO; everything is Apache-2.0.
- Organizations evaluating airsstack: open a discussion describing your current agent execution environment. Prioritization follows documented operational need.

## References

1. Claxton, Louis. *The AI-native SDLC playbook*. Claude Blog, Anthropic, 2026. URL: <https://claude.com/blog/the-ai-native-sdlc-playbook>
