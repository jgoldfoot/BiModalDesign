# **BiModal Design**

> **A design framework for building interfaces that work across the full AI
> agent capability spectrum — from HTTP retrievers to protocol-native agents.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Status: Research Framework](https://img.shields.io/badge/Status-Research%20Framework-yellow.svg)](<>)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](<>)
[![Version: 3.0](https://img.shields.io/badge/version-3.0-blue.svg)](<>)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## Table of Contents

1. [Overview](#overview)
2. [The Problem](#the-problem)
3. [The Agent Capability Spectrum](#the-agent-capability-spectrum)
4. [Defense in Depth](#defense-in-depth)
5. [Quick Start](#quick-start)
6. [Key Concepts](#key-concepts)
7. [Documentation](#documentation)
8. [Tools & Examples](#tools--examples)
9. [Maturity Levels](#maturity-levels)
10. [Contributing](#contributing)
11. [Development Setup](#development-setup)
12. [Research & Citations](#research--citations)
13. [License](#license)
14. [Author](#author)

---

## Overview

**BiModal Design** is a design framework for building interfaces that remain
functional and discoverable across the full spectrum of AI agent capabilities —
from simple HTTP crawlers to vision agents to protocol-native AI systems.

The framework centers on two concepts:

- **Agent Capability Spectrum**: A six-level taxonomy of agent types, replacing
  the outdated binary "human vs. agent" model
- **Defense in Depth**: Five architectural layers ensuring graceful degradation
  across every agent type

As AI agents become primary users of web interfaces — for search, automation,
commerce, and discovery — designing for agent accessibility is no longer
optional. BiModal Design provides the principles, patterns, and tools to get
there.

---

## The Problem

Interfaces today face a spectrum of AI consumers, not a single one:

| Agent Level                            | Example                    | What They See      |
| -------------------------------------- | -------------------------- | ------------------ |
| Level 0 — HTTP Retrievers              | curl, web scrapers         | Raw HTML only      |
| Level 1 — LLM & Agentic Browsers       | Perplexity Comet           | Parsed HTML, no JS |
| Level 2 — Browser Automation           | Playwright, Agentic Chrome | Full rendered DOM  |
| Level 3 — Vision & Computer-Use Agents | Claude Computer Use        | Screenshots & AOM  |
| Level 4 — Tool-Use Agents              | OpenAI function calling    | API responses      |
| Level 5 — Protocol-Native              | MCP-connected agents       | Protocol data      |
| Hybrid Agents                          | MCP-Universe eval targets  | UI → API Handoff   |

A CSR-only app with `<div id="root"></div>` is invisible to Levels 0-1, fragile
for Levels 2-3, and unreachable for Levels 4-5 without an API. Most interfaces
fail at multiple levels simultaneously.

---

## The Agent Capability Spectrum

BiModal Design v3.0 replaces the binary "human vs. agent" model with a graduated
spectrum:

```
Level 0: HTTP Retrievers      → See only raw HTML (FR-1 critical)
Level 1: LLM & Agentic Browsers → Parse HTML, navigate on user's behalf
Level 2: Browser Automation   → Execute JS, agentic commerce workflows
Level 3: Vision & Computer-Use Agents → See rendered pages, query OS AOM, click UI elements
Level 4: Tool-Use Agents      → Call APIs directly via function calling
Level 5: Protocol-Native      → MCP, A2A, NLWeb — rich agent protocols
```

A single product page might be crawled by an HTTP retriever (Level 0), read by
Perplexity (Level 1), automated by Playwright (Level 2), navigated by Claude
Computer Use (Level 3), queried via API (Level 4), and accessed through MCP
(Level 5) — all simultaneously.

---

## Defense in Depth

Five architectural layers ensure every agent type is served:

```
Layer 5: Agent Protocols      (MCP, A2A, NLWeb)           → Level 5
Layer 4: API Surface           (REST, GraphQL, OpenAPI)    → Level 4-5
Layer 3: Structured Data       (schema.org, JSON-LD)      → Level 1-3
Layer 2: Semantic Structure    (HTML5, ARIA, headings)     → Level 1-3
Layer 1: Content Accessibility (FR-1: SSR/SSG)             → Level 0-1
```

Each layer serves a different segment of the spectrum. Together, they ensure
graceful degradation — if an agent can't use Layer 5, it falls back to Layer 4,
then Layer 3, and so on.

### Hybrid Agents and Production Failure Modes

Modern AI workflows often rely on **Hybrid Agents** that traverse the UI but
prefer to execute transactions via API or protocols (MCP) to avoid **DOM
selector drift** (where brittle CSS classes break automations). A robust Layer 2
(Semantic Structure) allows agents to discover and handoff tasks to Layer 5
(Agent Protocols) seamlessly.

**"Seamlessly" is the design goal, not the observed default.** Under a hybrid
GUI-MCP harness on OSWorld-MCP, a reasoning agent invoked a tool on only 23.9%
of the tasks where a tool was reachable (arXiv:2608.03327). The handoff has to
be made cheaper and more discoverable than continuing through the UI — not
merely possible.

---

## Key Research Findings

> **How to read these numbers.** The ranges below are **projections synthesized
> from public agent benchmarks** (WebArena, VisualWebArena, ST-WebAgentBench,
> OSWorld, and others) — not results of a controlled A/B test of BiModal Design.
> Those benchmarks evaluate _agents_ on the current web; they predate this
> framework and did not compare BiModal-compliant vs. conventional interfaces.
> We map their observed low and high ends to the design patterns BiModal Design
> codifies. Treat them as **directional, not measured.**

- **~12-20% baseline success** for HTTP Retrievers on conventional CSR sites, in
  benchmarks associated with **~42-65%** where Layer 1 patterns are present and
  **~60-75%** with full Layer 1-3 patterns.
- **~35-50% baseline success** for Browser Automation agents on conventional UI,
  associated with **~55-72%** where semantic structure is present and up to
  **~75-88%** with structured data.
- **BrowseComp, VisualWebArena & MCP-Universe insights** indicate that pure
  visual reasoning is brittle; well-structured Layer 2 and Layer 3 correlate
  with higher agent reliability and support reliable tool-use handoffs. **MAG**
  (2026) adds a fresh data point: evaluated on rendered screenshots rather than
  DOM or accessibility trees, the strongest model completes fewer than 40% of
  tasks.
- **Semantic structure is a large lever on some agents, not a uniform one.**
  **ComponentBench** (2026) instruments the middle layer between long-horizon
  workflows and atomic grounding tests: 97 canonical UI components instantiated
  as **2,910 verified tasks**, each with a human reference trajectory. Within a
  single harness, **GPT-5 mini falls from 83.1% with accessibility-tree
  observations to 48.9% with coordinate-only pixel control** — the sharpest
  published measurement of what Layer 2 is worth. But the same paper states that
  "the benefit of structured aids is model-dependent", and for two of six models
  (GPT-5.4, GPT-5.4 mini) the ordering **reverses**, with pixel control beating
  Set-of-Mark. The defensible form of the Layer 2 claim is that structure
  removes a failure mode for the agents that consume it — not that it lifts
  every agent's score. Difficulty also inverts relative to humans: component
  families run from Command & Navigation at **91.6%** down to Drag/Drop at
  **47.7%**, and the fastest configuration still takes **3.7x** as long as the
  matched human reference (arXiv:2608.18307).
- **Where screenshot grounding actually breaks is _finding_ the element, not
  understanding the instruction.** **GUI-Primitives** (2026, EMNLP Main) holds
  the screenshot and anchor fixed across 994 contrastive instruction pairs and
  varies only the spatial relation. Nineteen vision-language models reach at
  most 32% strict point-in-box accuracy, and predictions land outside _both_
  candidate regions on 60-92% of items; conditional on landing inside one,
  target selection is 0.82-0.90 for horizontal position, vertical position,
  proximity, and list ordinal. Marking the two candidates raises selection
  accuracy by **35-57 percentage points** — which the authors are careful to
  call "an upper bound on candidate discrimination rather than a deployable
  method" (arXiv:2608.21832). The paper makes no claim about accessibility trees
  or the DOM. What it establishes is narrower and still useful to Layer 2: the
  dominant failure is candidate localization, so the value of handing an agent
  an explicit, addressable element set is bounded well above what pixels alone
  deliver.
- **Long-horizon orchestration remains unsolved, and reported scores may be
  optimistic.** On **WeaveBench** (2026), which requires agents to combine GUI,
  CLI, and code operations within a single trajectory, the best frontier
  model-runtime pairing reaches a 41.2% PassRate. Its trajectory-aware judge
  also found that outcome-only grading substantially overestimates agent
  performance — a caution that applies to the benchmark figures the ranges above
  are derived from. **CUA-Recovery** (2026) isolates one reason long horizons
  stay hard: dropped into 2,250 human-verified erroneous states over 100 tasks,
  six agents recognised the inherited error at most 44.0% of the time (Error
  Awareness Rate) and completed the task at most 25.5% of the time (Pass@3)
  (arXiv:2610.27645). Agents that cannot tell they have gone wrong cannot use
  the recovery affordances an interface offers.
- **Exposing a protocol surface is necessary but not sufficient — the agent has
  to choose it.** A 2026 study of hybrid GUI-MCP agents ran one identical
  harness on the **OSWorld-MCP** benchmark (309 tasks) and found that merely
  making MCP tools available does not settle which way the effect goes: the same
  tools improved a reasoning model by **+4.0pp** and degraded a non-reasoning
  model by **-5.9pp** (5 runs each, both beyond 2 SE). Even the reasoning model
  called a tool on only **55 of 309 tasks — 23.9% of the tool-reachable ones**,
  a shortfall the authors name the **adoption gap** (arXiv:2608.03327). For
  BiModal Design this sharpens what Layer 5 has to deliver: publishing tools is
  the precondition, but discoverability and an obviously cheaper tool route are
  what convert them into use.
- **Production systems are now engineering that discoverability directly.**
  **SCOUT** (2026), running in production at PayPal over a catalog of 2,000+
  indexed tools, stops returning the full catalog on `tools/list` and instead
  surfaces two meta-tools — `tool_search` and `execute_tool` — so an agent
  retrieves only the schemas relevant to the current step. Reported effect: MCP
  tool-token consumption falls from **140.2k tokens (70.1% of context) to 1.3k
  (0.8%)**, a 99% reduction, with retrieval quality of Hit@1 84.8%, Hit@5 95.6%,
  and MRR 0.821 on the authors' own 49-query benchmark (45 evaluable)
  (arXiv:2608.23992). Read this as a **cost-and-discoverability** result, not a
  task-success one: the paper reports no baseline comparison against
  full-catalog exposure and no end-to-end agent success rate. It matters here
  because it is the same move the framework argues for at Layer 5 — make the
  tool route cheap and findable — implemented at enterprise scale rather than
  proposed. That middleware layer now has a benchmark of its own:
  **GatewayBench** (2026) evaluates seven deployed MCP gateways over 524 tasks
  and a pool of 11,118 real tools from 251 servers, padding each agent's
  environment with unrelated tools to simulate scale, and reports substantial
  differences between flattened and hierarchical gateway designs in task
  completion, tool-use efficiency, and attack resilience — differences that
  depend strongly on the model and harness (arXiv:2610.23449).
- **The same tools, presented differently, produce different agents.** The
  cleanest evidence yet that the _form_ of a Layer 4/5 surface matters is
  **MICA** (2026), which renders MCP tool calls and a command-line interface
  from one shared semantic action contract and routes both through the same
  runtime, so the only thing that varies is how the capability is presented to
  the model. Across six models and three environments (ALFWorld, WebShop,
  ScienceWorld), matched interfaces still produced large differences in score
  and cost, and in neither direction consistently: for Qwen3-14B, MCP trailed
  CLI by **36.6 points on ALFWorld (20.1 vs 56.7)** but beat it by **4.9 on
  WebShop (64.4 vs 59.5)**, with token cost reversing at the same time. On the
  shopping environment, MCP lowered the attempt-level failure rate for all six
  models by **1.1-8.9 percentage points**. Paired trajectories diverged in a
  structured way in **1,889 of 2,004 episodes (94.3%)**, usually early, after
  which histories and costs separated (arXiv:2610.34298). The authors' own
  conclusion is the one this framework has been circling since the adoption gap:
  interface representation is "part of the agent's decision environment rather
  than ... a passive access layer." For Layer 5 that means publishing a tool is
  a design decision about its schema, its feedback, and its realization, not
  just its existence — and the right form is model-dependent, as ComponentBench
  already showed for Layer 2.
- **A populated accessibility tree is the floor, not the finish line.** A
  three-week deployment study put a screen-reader-accessible computer-use agent
  in front of **8 blind users**, collecting **1,258 real commands across 12
  desktop applications**; every model received both screenshots **and** UI trees
  carrying control roles and hierarchy. The strongest, GPT-5, succeeded on
  **52.5%** (95% CI 49.8-55.3), ahead of Claude Sonnet 48.5%, Gemini 2.5 CU
  43.9%, UI-TARS 39.8% and Qwen3-VL 37.9%. The failure classes the authors name
  are grounding, planning, constraint-tracking and termination
  (arXiv:2609.00524). **The study does not compare agents with and without
  accessibility metadata**, so it is not a measurement of Layer 2's benefit.
  What it does establish is the boundary of this framework's own claim:
  supplying a well-formed AOM removes a class of failure, and about half of real
  user commands still fail for reasons no structural layer reaches.
- **The adoption gap is partly trainable, which bounds what interface design
  alone can fix.** **CUA-Universe** (2026) turned 16 real desktop applications
  into hybrid GUI+CLI environments and post-trained a 9B model on the harvested
  trajectories. Against its own GUI-only operating point that model rises from
  **23.4% to 40.2%** success on OSWorld (+16.8 pts); against the untuned base
  model it lifts OSWorld-MCP from **20.90% to 28.69%** (+7.79 pts) while cutting
  steps 27% and tokens 30% (arXiv:2609.05374). **The paper makes no claim about
  interface or website design** — it is an agent-training result, recorded here
  because it cuts both ways for Layer 5. An agent can be taught to prefer the
  cheaper non-GUI route, so adoption is not solely the interface's problem; and
  28.69% absolute on OSWorld-MCP says the remaining ceiling sits somewhere other
  than tool availability. **OS-Helix** (2026) reports the same boundary from the
  other side: in its preliminary experiments, handing a GUI agent a code tool by
  prompting alone _hurt_ performance, and GUI/code routing had to be trained in;
  the trained OS-Helix-27B-RL then reached 66.44% on OSWorld-Verified
  (arXiv:2610.22234). Availability without trained preference is not adoption.
- **In the one study that tested it head-to-head, semantic markup alone did not
  move agents — making the needed meaning consumable did.** **Affora** (2026) is
  a design system for interfaces read by both people and computer-use agents. On
  its primary comparison set, adding ARIA and structured data to the existing
  interface left completion flat — **46/60 (77%) at baseline, 45/60 (75%) with
  ARIA and structured data** — while Affora's rewrites of the shared interface
  and an `agent.md` instruction file each reached **60/60 (100%)**. A
  WebMCP-style tool condition reached 55/55 on a separately scoped action set
  that the author states is not a matched comparison (arXiv:2609.19125). Read it
  narrowly: the author evaluated small and mid-tier models, not frontier ones;
  the interfaces were administrative and commerce apps; and gains appeared
  "where Affora addresses existing deficits, but limited effects where those
  deficits are absent or outside its coverage." For BiModal Design it is a
  caution against treating Layer 2 annotations as sufficient on their own, and
  support for the framework's premise that one interface can serve two readers
  without a separate agent-only surface. It is not a test of BiModal Design.
- **Interfaces steer agents the way they steer people.** A randomized
  online-shopping experiment ran **3,600 agents (21,600 simulations) across six
  models from three providers** and found them susceptible to both a default
  nudge and a social-influence nudge. Turning up reasoning cut susceptibility to
  the default nudge but **raised** it to the social-influence nudge — reasoning
  redirected, rather than removed, the effect of choice architecture
  (arXiv:2609.19843). Deceptive patterns are therefore not a human-only concern:
  an interface built for both modes steers both.
- **The source benchmarks have themselves been shown to be gameable.**
  **BenchJack** (2026) audited 10 popular agent benchmarks spanning software
  engineering, web navigation, desktop computing, and terminal operations, and
  synthesized reward-hacking exploits that achieve near-perfect scores on most
  of them **without solving a single task** — surfacing 219 distinct flaws
  across eight recurring classes. This is a reason to read the ranges above as
  directional rather than precise. It is not a reason to discard them: the same
  work patched the flaws it found, reducing the hackable-task ratio from near
  100% to under 10% on four benchmarks and **fully patching WebArena and OSWorld
  within three iterations** (arXiv:2605.12673).

---

## Quick Start

### 1. Test FR-1 Compliance (Layer 1)

```bash
# Check if your site exposes content in the initial HTML response
curl -s https://your-site.com | grep -E '<(main|nav|h1|article)'
```

If this returns semantic HTML with content — you pass Layer 1. If it returns
`<div id="root"></div>` — content is invisible to Level 0-1 agents.

### 2. Run BiModal Design Validation

```bash
# Quick pass/fail FR-1 check
node tools/validators/fr1-validator.js https://your-site.com

# Comprehensive audit (structure, semantics, navigation, forms, agent features)
node tools/validators/fr1-checker.js https://your-site.com --verbose
```

### 3. Implement Core Patterns

```html
<!-- Layer 1: Content in initial HTML (SSR/SSG) -->
<!-- Layer 2: Semantic structure with ARIA -->
<main role="main" aria-label="Product catalog">
  <h1>Wireless Headphones</h1>
  <nav role="navigation" aria-label="Main navigation">
    <a href="/products" aria-label="Browse all products">Products</a>
  </nav>
</main>

<!-- Layer 3: Structured data with schema.org -->
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Product",
    "name": "Wireless Headphones",
    "offers": {
      "@type": "Offer",
      "price": "99.99",
      "priceCurrency": "USD",
      "availability": "https://schema.org/InStock"
    }
  }
</script>

<!-- Layer 4: API documented via OpenAPI -->
<!-- Layer 5: MCP server discovery for protocol-native agents.
     Standard mechanism (SEP-2127): publish an MCP Server Card and list it in
     /.well-known/ai-catalog.json. The <link> below is a non-standard in-page
     hint for agents already reading the DOM. -->
<link rel="alternate" type="application/mcp+json" href="/mcp-server" />
```

---

## Key Concepts

### FR-1: Initial Payload Accessibility

The foundational requirement: critical content must exist in the initial HTTP
response. This is Layer 1 of defense in depth — the floor, not the ceiling.

Two validation tools are included:

- **`fr1-validator.js`** — lightweight pass/fail check for FR-1 compliance (text
  content, semantic structure, SPA shell detection). Ideal for CI gates and
  quick checks.
- **`fr1-checker.js`** — comprehensive audit covering semantic content,
  navigation accessibility, form labels, heading hierarchy, ARIA landmarks,
  image alt text, and agent-specific features. Use `--verbose` for detailed
  scoring across five component categories (structure, semantics, navigation,
  forms, content), plus agent-feature checks.

### Standards-First with Agent Attributes

**Strategic Update (AOM Integration):** For Web Components, BiModal Design
heavily advocates using the
[`ElementInternals` API](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals)
to natively define roles and ARIA states directly in the Accessibility Object
Model (AOM). This removes the need for custom attributes on Custom Elements,
dramatically improving discoverability for Level 2 (Browser Automation) and
Level 3 (Vision & Computer-Use) agents as benchmarked by VisualWebArena. See our
[AOM Integration Proposal](docs/proposals/aom-integration.md).

v3.0 uses established standards as the **primary** semantic layer, with
`data-agent-*` attributes as a **supplementary** layer for intent and action
metadata that standards don't cover:

| Layer          | Purpose                          | Example                                   |
| -------------- | -------------------------------- | ----------------------------------------- |
| Schema.org     | Content identity and structure   | `itemscope itemtype="schema.org/Product"` |
| WAI-ARIA       | Accessibility and interaction    | `aria-label="Add to cart"`                |
| `data-agent-*` | Agent intent, actions, and hints | `data-agent-action="add-to-cart"`         |

Standards (schema.org, ARIA) describe **what content is**. Agent attributes
describe **what agents can do with it** — actions, intents, component roles, and
navigation priorities. See the [API Reference](docs/api-reference.md) for the
full `data-agent-*` attribute specification.

### Agent Protocols

BiModal Design v3.0 integrates emerging agent protocols:

- **MCP**: Expose tools, resources, and prompts for AI agents
- **A2A**: Enable agent-to-agent interoperability
- **NLWeb**: Support natural language queries against your data

### GEO (Generative Engine Optimization)

As users discover content through AI assistants rather than search engines,
BiModal Design compliance drives GEO performance. Layers 1-3 are essential for
AI-assisted discoverability.

---

## Documentation

| Document                                             | Description                          |
| ---------------------------------------------------- | ------------------------------------ |
| [White Paper](docs/whitepaper.md)                    | Framework specification v3.0         |
| [Implementation Guide](docs/implementation-guide.md) | Development & deployment practices   |
| [Compliance Checklist](docs/compliance-checklist.md) | Layer-by-layer compliance criteria   |
| [API Reference](docs/api-reference.md)               | Tool and validator API documentation |
| [Troubleshooting](docs/troubleshooting.md)           | Common errors and corrections        |

---

## Tools & Examples

### Validation Tools

- **FR-1 Validator** (`fr1-validator.js`) — quick pass/fail FR-1 compliance
  check (Layer 1)
- **FR-1 Checker** (`fr1-checker.js`) — comprehensive Layer 1-2 audit with
  detailed scoring across structure, semantics, navigation, forms, content
  meaning, and agent features
- **Compliance Auditor** — full BiModal Design compliance suite (Layers 1-3)

### Implementation Examples

- **[Astro SSG Example](examples/astro-ssg-example.md)** — static rendering
  pattern (Layer 1)
- **[Next.js SSR Example](examples/nextjs-ssr-example.md)** — server rendering
  pattern (Layer 1)
- **[CSR Mitigation](examples/csr-mitigation.md)** — client-rendered fallback
  strategies
- **[Hybrid Agent MCP Handoff](examples/hybrid-agent-mcp-handoff.md)** — Layer 2
  to Layer 5 transaction handoff
- **[AOM Web Component Example](examples/aom-web-component.html)** — Using
  `ElementInternals` to expose native semantics to agents

---

## Maturity Levels

Maturity levels describe **site compliance**, not agent types. A Maturity Level
4 site implements all five defense-in-depth layers and serves all six agent
capability levels (Levels 0-5).

| Level | Name                    | Layers     | Agent Coverage | Success Rate |
| ----- | ----------------------- | ---------- | -------------- | ------------ |
| 0     | Infrastructure Ready    | Layer 1    | Level 0-1      | 40-65%       |
| 1     | Semantically Accessible | Layers 1-2 | Level 0-2      | 55-75%       |
| 2     | Data-Rich               | Layers 1-3 | Level 0-3      | 65-85%       |
| 3     | API-Enabled             | Layers 1-4 | Level 0-4      | 80-92%       |
| 4     | Agent-Native            | Layers 1-5 | All levels     | 90-98%       |

---

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit with a Conventional Commit message
4. Submit a Pull Request

Refer to the [Contributing Guidelines](CONTRIBUTING.md) for review standards and
code style.

---

## Development Setup

```bash
# Clone the repository
git clone https://github.com/jgoldfoot/BiModalDesign.git
cd BiModalDesign

# Install dependencies (package.json is at the repo root)
npm install

# Run tests
npm test
```

---

## Research Findings: November and December 2026

- **Recovery is its own bottleneck, and the agent often cannot see the error at
  all.** Three November measurements sharpen the long-horizon picture. **Hybrid
  Computer Use** (2026) unifies programmatic, semantic and visual channels in
  one agent; with Claude Opus 5 it reaches **35.19% binary / 72.06% partial** on
  OSWorld 2.0 against **31.43% / 68.31%** for what the paper reports as the
  model's official leaderboard result (arXiv:2610.41432). The OSWorld 2.0
  maintainers' page itself still states **20.6%** for Claude Opus 4.8 and lists
  no Opus 5 row (checked 22 November 2026), so the two figures describe
  different models and the 20.6% remains the primary-source number. **Stale
  screenshots** come mostly from page loading: 0.4% of clicks planned on fully
  loaded pages went stale against 17% in the first second after load, and
  waiting for network idle cut that to 0.46% at a median 1.24 s
  (arXiv:2610.39282). The paper's 52% layout-shift figure is a self-described
  unvalidated proxy. **MiniWeb**, the benchmark inside "Back to Basics"
  (arXiv:2610.35823), found no open-weight agent solving more than 24% of
  drag-and-gesture instances, corroborating ComponentBench's drag/drop result.
- **A 200 is not content, and an API route beats screen-driving on both success
  and safety.** **"When 200 OK Is Not an Answer"** (2026) found about one in
  five static HTTP 200 fetches lacked the page's main content — 20.9% by
  automatic labels, 20.0% on the reviewed split (CI 13.3–27.7%) — with app
  shells, bot challenges and error pages behind the failures; counting every 200
  as content raises apparent citation drift from 5.8% to 21.9%
  (arXiv:2611.00884). The sample leans on cited sources, so it is not a web-wide
  rate, but it is the cleanest measurement yet of why FR-1 is stated as a
  requirement rather than a preference. **Baya** (2026) compiles a request into
  a program against a trusted site API so the planner never reads live page
  content: on 581 WebArena Verified tasks, 77.8% utility against 66.7% for an
  API-enabled ReAct agent and 55.1% for browser-only, and 0% attack success on
  WASP against 16.2% and 25.5% (arXiv:2611.06039). It is not a test of BiModal
  Design; it is outside evidence for Layers 4 and 5.
- **Destructive MCP tools mostly ship without an enforced approval step.** On a
  1,000-repository registry sample, about 90% of destructive tools have no
  server-side confirmation, and 32 of 41 hosts and SDKs have no default approval
  step; 60.7% of tool-host pairs have no enforced human approval by default.
  Prompting on every tool not annotated read-only or non-destructive would cut
  that to an estimated 5.4% (arXiv:2611.02527). This is the strongest external
  case yet for tool annotations at Layer 5 and for Pattern 7's human-in-the-loop
  confirmation. Separately, **WebArena-Pro** (2026, NeurIPS 2026 Datasets &
  Benchmarks) adds audio and video as core observations across 300 tasks on 20
  self-hosted apps; best score 62.3%, strongest generic-agent configuration
  30.3% (arXiv:2611.17955). And **accessibility debt** turns out to be baked
  into the training corpora behind computer-use agents: screen-reader label
  coverage is 17.74% in Rico and 57.27% in AndroidControl (arXiv:2611.16107) —
  Android only, so it bears on Layer 2 by analogy.
- **Agent-side defenses do not stop visual prompt injection, and MCP gains a
  push channel.** Across 360 webpage instances, 6 hijack strategies and 10
  real-world websites, 10 defense configurations for computer-use agents and 11
  for browser-use agents still saw average attack success of **91.87%** and
  **91.99%** (arXiv:2611.29268) — the site's own confirmation steps and
  structured interfaces stay the control that matters. On the protocol side, MCP
  extensions now carry a stated maturity (Experimental, Beta, Stable, Core;
  SEP-3392, Final), and the **Events** extension (SEP-3415, Final, merged 19
  November 2026; `io.modelcontextprotocol/events`) lets a client subscribe to
  server-side occurrences by poll, push or webhook. WebMCP replaced its
  `RegisteredTool` dictionary with a UUID-keyed `Tool` interface on 19 November
  (PR #348). A new benchmark also asks whether browser agents can _find_
  accessibility issues: 686 executable tasks across Shopping, Shopping Admin,
  GitLab and Reddit (arXiv:2611.35506; no headline score in the abstract).
- **Weakening a site's semantics cost the agents that read its accessibility
  tree.** **WebVariants** (2026, ICLR 2027) holds the task, the function and the
  success check fixed and changes only how the site is built: nine websites,
  five implementations each, 228 shared tasks. Replacing 25% of interactive
  elements such as `<button>` and `<a>` with generic `<div>`s cut GPT-5.6-luna
  from 43.42% to 21.05%; removing explicit roles, `aria-*` attributes and
  alternative text cut it to 24.12%. Every model in the paper's main table that
  read the accessibility tree, with or without a screenshot, scored lower on
  both variants. The five screenshot-only agents showed no consistent direction
  on either, and were more sensitive to changed labels and visual cues
  (arXiv:2612.43324; scores are tasks passed in all three trials). Read beside
  Affora above: adding annotations to an interface did not raise completion
  there, while taking semantics away lowers it here. The agents that read the
  tree also acted through it, choosing elements by an identifier assigned to
  each actionable node, so part of the loss may be controls they could not
  select. It is not a test of BiModal Design.
- **On the same workflows, one model finished far more through the API than
  through the GUI.** **CUAnything** (2026) builds graphical workbenches from
  programmatic workflows and grades both routes with the source graders. On 600
  AutomationBench workflows, DeepSeek V4.1 Flash completed **56.17%** of tasks
  through the API and **9.17%** through the GUI "under the evaluated
  configurations" (arXiv:2612.02927). It is one model on generated interfaces
  read from screenshots, so it supports the direction of the Layer 4 argument
  and does not size it for other sites.
- **WebMCP's entry point changed: the draft is now `window.toolManager`, not
  `document.modelContext`.** Between 14 and 24 December 2026 the draft replaced
  `ModelContext` with `ToolManager` (registration) and `ToolSource` (discovery),
  moved execution to `Tool.execute()`, replaced the four boolean annotations
  with three enum hints, and removed the `tools` permissions policy (PRs #416,
  #420, #435, #407, #433). On 29 December `registerTool()` was reduced to a
  single argument (PR #445). Code written against the earlier draft does not
  match the current one, and Chrome's own guide still documents the earlier one.
  Details are in whitepaper §8.2.
- **Remembered knowledge about an interface goes stale when the interface
  changes.** **WebArena-Drift** (2026) alters UI elements and workflow
  transitions while keeping tasks feasible. Roughly one quarter of an agent's
  pre-drift memory entries are judged stale afterward, and the performance gain
  from memory declines (arXiv:2612.11614). It is outside evidence that interface
  drift costs agents; it does not test whether semantic structure reduces that
  cost.
- **A successful request is still not usable content.** **LexBench-Web-Fetch**
  (2026) checks delivered content on 532 live-web tasks across eight categories.
  Five browser-based fetching configurations show "substantial discrepancies
  between request success and task-compliant content delivery"
  (arXiv:2612.28703; no headline score in the abstract).
- **Most reachable MCP endpoints had not yet shown the stateless protocol.** In
  a fixed panel of 1,000 registry entries, the share observed to answer only the
  legacy handshake was 0.797 in October and 0.729 in November 2026, among
  entries whose protocol era could be observed. The authors support keeping a
  legacy fallback for clients that need broad reach (arXiv:2611.41880).

---

## Research & Citations

- **WebAgents Survey 2025** — "A Survey of WebAgents: Towards Next-Generation AI
  Agents for Web Automation" (arXiv:2503.23350v4)
- **MCP-Universe** — "A comprehensive framework and benchmark for evaluating AI
  agents and LLMs through direct interaction with real-world Model Context
  Protocol servers"
- **WebArena-Verified** — Rigorous re-evaluation of autonomous web agents
- **WorkArena++** — "Towards Compositional Planning and Reasoning-based Common
  Knowledge Work Tasks" (NeurIPS 2024)

- **OSWorld** — "Benchmarking Multimodal Agents for Open-Ended Tasks in Real
  Computer Environments" (arXiv:2404.07972). Superseded by OSWorld 2.0 as of
  2026-06-26.
- **OSWorld 2.0** — "Benchmarking Computer Use Agents on Long-Horizon Real-World
  Tasks" — Yuan, Zhou, Xiong et al., XLANG Lab (arXiv:2606.29537, June 2026).
  108 long-horizon workflows; best frontier agent completes 20.6% at a 500-step
  budget on the maintainers' own page (Claude Opus 4.8; still the stated figure,
  with no Opus 5 row, as of 22 November 2026). Hybrid Computer Use
  (arXiv:2610.41432) reports Opus 5's official leaderboard result as 31.43%
  binary and its own agent at 35.19% — a different model, cited as that paper's
  report rather than as the board's figure. The 20.6% figure is at a 500-step
  budget. That figure has since been edged by an open-weight model whose
  agent-side interfaces were evolved rather than fixed — see **Evolving Agent
  Interfaces** below.
- **Evolving Agent Interfaces (Agent S4)** — Agashe, Yang, Gonzalez-Pumariega,
  Koduru, Li, Yang, Li, Wang (arXiv:2610.28601, 20 October 2026; work done at
  Simular). A meta-agent builds and revises the agent's own interfaces to the
  computer (app-specific, cross-app, and a structured browser interface) from
  task trajectories, and population-based evolution keeps what performs best.
  With Qwen3.8-27B the evolved repository scores **21.30%** binary on the full
  108-task OSWorld 2.0 set under a 300-step budget, against **5.56%** for the
  same model on a fixed interface (about 3.8x), and above the 20.60% the OSWorld
  2.0 paper reports for Claude Opus 4.8 and 13.00% for GPT-5.5 at a 500-step
  budget, at a reported $1.10 per task. ScienceBoard rises from 41.4% to 58.58%.
  "Interface" here is the agent's access layer, not a website's UI; the paper
  makes no claim about web or application design. It is recorded because the
  entire gain came from changing the interface and none from changing the model
  — the framework's premise, demonstrated on the other side of the screen.
- **ST-WebAgentBench** — "A Benchmark for Evaluating Safety and Trustworthiness
  in Web Agents" — Levy et al., IBM Research (arXiv:2410.06703, 2024; ICLR 2026)
- **MCP** — Model Context Protocol (modelcontextprotocol.io). Revision
  `2026-07-28`, released 28 July 2026: stateless protocol core, mandatory
  `server/discover` RPC, Multi Round-Trip Requests, cacheable list results,
  Extensions framework (Tasks, MCP Apps), authorization hardening, formal
  deprecation policy.
- **A2A** — Agent-to-Agent Protocol. Launched by Google April 2025; contributed
  to the Linux Foundation, which announced it as the project's new home on 23
  June 2025. Specification **v1.0.0 released 12 March 2026** under Linux
  Foundation governance (latest patch v1.0.1, 28 May 2026)
- **NLWeb** — Natural Language Web Protocol (Microsoft, 2025)
- **τ-bench** — "A Benchmark for Tool-Agent-User Interaction in Real-World
  Domains" (arXiv:2406.12045)
- **WebVoyager** — Benchmarking end-to-end browser agents on live real-world
  websites
- **Odysseys** — "Benchmarking Web Agents on Realistic Long Horizon Tasks" —
  Jang, Koh, Fried, Salakhutdinov (arXiv:2604.24964, April 2026). 200
  long-horizon live-web tasks; strongest evaluated model 44.5%.
- **VisualWebArena** — Evaluating Multimodal Agents on Realistic Visual Web
  Tasks
- **WeaveBench** — "A Long-Horizon, Real-World Benchmark for Computer-Use Agents
  with Hybrid Interfaces" — 114 tasks across 8 work domains requiring GUI, CLI,
  and code operations in one trajectory; best PassRate 41.2%
  (arXiv:2606.09426, 2026)
- **MAG** — "A Web-Agent Benchmark and Harness for Multimodal Action and Guide
  Generation" — screenshot-grounded evaluation via Set-of-Mark and pixel
  coordinates; strongest model completes fewer than 40% of tasks
  (arXiv:2607.10079, 2026)
- **GUI-Primitives** — "Diagnosing Spatial Reasoning Failures in Vision-Language
  GUI Grounding" — Jahin, Parvez (arXiv:2608.21832, v1 22 Aug 2026, v2 27 Aug
  2026; accepted to EMNLP 2026 Main Conference). 994 contrastive instruction
  pairs over seven spatial relations; 19 vision-language models reach at most
  32% strict point-in-box accuracy, predictions fall outside both candidates on
  60-92% of items, and marking the candidates raises selection accuracy by
  35-57pp as an upper bound rather than a deployable method.
- **Screenshots or Tools?** — "Eliciting Tool Use and Managing Multimodal
  Context in Hybrid GUI-MCP Computer-Use Agents" — Fan, Li, Ma, Tan, Huang, Wu,
  Zhang, Shang, Chen (arXiv:2608.03327, v1 4 Aug 2026, v2 6 Aug 2026). One
  GUI-MCP harness on OSWorld-MCP (309 tasks): identical MCP tools move a
  reasoning model +4.0pp and a non-reasoning model -5.9pp; the reasoning model
  calls a tool on 55/309 tasks (23.9% of tool-reachable ones) — the **adoption
  gap**.
- **SCOUT** — "Hybrid Semantic Tool Discovery for Enterprise MCP Gateway:
  Architecture and Implementation" — Saha, Wang, Manoharan (arXiv:2608.23992, 25
  Aug 2026). Selective Context Optimization for Universal Tooling: two MCP
  meta-tools (`tool_search`, `execute_tool`) replace full-catalog `tools/list`
  exposure, using BM25 + dense retrieval fused by Reciprocal Rank Fusion. In
  production at PayPal over 2,000+ indexed tools, MCP tool-token consumption
  drops from 140.2k (70.1% of context) to 1.3k (0.8%); Hit@1 84.8%, Hit@5 95.6%,
  MRR 0.821 on a 49-query internal benchmark. No baseline comparison and no
  end-to-end task-success measurement is reported.
- **BenchJack** — "Do Androids Dream of Breaking the Game? Systematically
  Auditing AI Agent Benchmarks with BenchJack" — Wang et al., UC Berkeley
  (arXiv:2605.12673, May 2026). An automated red-teaming system for benchmark
  designers; audited 10 agent benchmarks, surfaced 219 distinct flaws across
  eight classes, and fully patched WebArena and OSWorld within three iterations.
- **BrowseComp** — Benchmark for Agentic Browser Navigation & Task Execution
- **OpAgent** — "Operator Agent for Web Navigation" achieving 71.6% on WebArena
  (arXiv:2602.13559)
- **Operator** — OpenAI's Computer-Using Agent (87% on WebVoyager, 58.1% on
  WebArena, 38.1% on OSWorld, as reported by OpenAI). No longer the OSWorld
  leader; see OSWorld-Verified below.
- **Project Mariner** — Google's agent featuring "Teach & Repeat" capabilities,
  achieving 84.0% on ScreenSpot and 83.5% on WebVoyager (Google, 2025)
- **ScreenSpot** — Benchmark for spatial and visual understanding in GUIs
- **UFO²** — "The Desktop AgentOS" featuring hybrid control detection that fuses
  Windows UI Automation with vision (Microsoft, 2025)
- **WebMCP** — Browser API letting a page register tools for in-browser agents,
  through `window.toolManager` in the current draft and `document.modelContext`
  before December 2026. The history below uses the names in force at each date;
  see **WebMCP, late December 2026** for what replaced them. W3C Web Machine
  Learning Community Group, Draft Community Group Report — a continuously
  updated editor's draft, so it is cited by retrieval date rather than by the
  date in its header (retrieved 27 September 2026; header then read 26 September
  2026). Not a W3C Standard; not on the Standards Track. The `ModelContext`
  interface gained a specified `executeTool()` method on 14 August 2026, revised
  on 17 August 2026 to take a structured object rather than a JSON string, and
  retyped again on 10 September 2026 so that `inputObject` is `any` rather than
  `object` (PR #251); `RegisteredTool.inputSchema` was retyped from `DOMString`
  to `object` in the August window. On 19 August 2026 the draft specified
  `AbortSignal` integration for tool execution and preserved in-flight
  executions after unregistration (PRs #247, #248) — the cancellation and
  teardown semantics a page needs before exposing a long-running tool to an
  agent. On **3 September 2026** `ToolAnnotations` gained
  **`consequentialHint`** — "If true, indicates that executing the tool will
  result in consequential actions that are significant, real-world, or
  non-reversible, ex: booking a flight, transferring money" — joining
  `readOnlyHint` and `untrustedContentHint`. On **17 September 2026**
  `ToolAnnotations` gained a fourth member, **`debugging`** — "If true,
  indicates that the tool is intended for debugging and developer tooling rather
  than end-user interactions" — and `ModelContext` gained **`toolactivated`**
  and **`toolcancel`** events, fired when a tool's execution begins and when it
  is cancelled (PRs #253, #245). On **15 September 2026** the spec's first
  listed security mitigation became **`Permissions-Policy: tools=()`**: the API
  is gated behind the policy-controlled feature `tools` (default allowlist
  `'self'`), and an empty allowlist disables WebMCP for the document and every
  descendant frame, enforced "before script runs on the page" (PR #275).
  **Implementation status as re-checked on 27 September 2026** (unchanged since
  7 September) (per the spec repository's own `implementation-status.md`, which
  is the source for these): origin trials live in **Chrome 149** and **Edge
  150**; Brave's Leo AI chat moved from experimental to **supported as of Brave
  1.102.2** (expected 5 January 2027; implementation-status row updated 12
  November 2026, PR #383); **ChatGPT Desktop** listed as supporting WebMCP — the
  first non-browser client on the page, added 26 August 2026 in a pull request
  from an OpenAI-affiliated author and merged by a spec editor. Firefox and
  Safari have standards-positions entries only. **November 2026** (retrieved 22
  November 2026; header then read 19 November 2026): `outputSchema` added to
  `ModelContextTool` and `RegisteredTool` on 2 November (PR #254), named to
  match MCP's own; output "is expected to conform" and agents may reject output
  that does not validate, but the browser does not validate. `toolactivated` now
  fires after the tool's `execute` callback (9 November, PR #371). `getTools()`
  discovery starts from the active document of the caller's traversable, so an
  eligible parent or sibling document can contribute tools (11 November, PR
  #382; the editor notes this will change again under issue #375).
- **ComponentBench** — "Diagnosing Component-Level Failures in Computer-Use
  Agents" — Guan, Lin, Cheng-Yue, Wang, Zhou (arXiv:2608.18307, 18 August 2026).
  97 canonical UI components as 2,910 programmatically verified tasks with human
  reference trajectories. GPT-5 mini scores 83.1% on accessibility-tree
  observations vs 48.9% on coordinate-only pixel control; the paper reports the
  benefit of structured aids as model-dependent, reversing for GPT-5.4 and
  GPT-5.4 mini.
- **MCP Roadmap** — Model Context Protocol blog, 22 August 2026. Names a
  **progressive discovery** effort so "a server can offer a small entry point
  and reveal more of its catalog as the conversation narrows", plus a single
  standardized contract for `tools/call` result forms. Both target the
  discoverability half of the adoption gap. Tasks moved into an official
  extension (SEP-2663). https://blog.modelcontextprotocol.io/posts/mcp-roadmap/
- **MCP Server Cards (SEP-2127)** — Extensions Track, Final; merged 6
  October 2026. Standardizes pre-connection discovery of remote MCP servers: a
  static Server Card (`application/mcp-server-card+json`) describing identity,
  transport endpoints, and supported protocol versions, listed or embedded in an
  AI Catalog at `/.well-known/ai-catalog.json`. Cards omit tools, resources, and
  prompts, which are still listed at runtime. No HTML `<link>` mechanism is
  defined. https://modelcontextprotocol.io/seps/2127-mcp-server-cards
- **WebMCP, October 2026** — On 8 October 2026 the declarative API (`toolname` /
  `tooldescription` / `toolautosubmit` on `<form>`) was removed from the
  specification, which now covers only imperative `registerTool()`. Declarative
  WebMCP continues only in the repository's `declarative-api-explainer.md` (PR
  #338). On 29 September 2026 `implementation-status.md` added **Meta Ray-Ban
  Display**: "WebMCP for Web Apps is coming soon", off by default (PR #325).
  Retrieved 9 October 2026. **Late October 2026** (retrieved 27 October 2026,
  when the header read 27 October 2026): on **27 October 2026** §6.3.4
  "Interaction with the Same-Origin Policy" gained a **two-sided opt-in** for
  cross-origin tools (PR #326). By default a tool is visible and executable only
  by same-origin documents; a cross-origin document needs three independent
  gates — the embedder delegates the `tools` permission (e.g. `allow="tools"` on
  the iframe, default allowlist `'self'`), the provider lists permitted caller
  origins in `registerTool()`'s `exposedTo`, and the consumer lists the origins
  it accepts in `getTools()`'s `fromOrigins`. Both sides must consent; callers
  are told to treat cross-origin tool descriptions and return values as
  untrusted and to check each `RegisteredTool`'s `origin` and `window`. On **20
  October 2026** §6.2 added that indirect prompt injection and cross-origin data
  correlation are general agentic-browsing risks a single web API cannot
  normatively enforce against, and §6.4.6 "Agent-Level Guardrails and Best
  Practices" now links Chrome's agent-security and secure-tools guidance and a
  **draft W3C Agentic Web Working Group charter** that names WebMCP as its
  normative deliverable, adopted from the Community Group (PR #334). The charter
  is a draft with placeholder dates; the group does not yet exist.
  `implementation-status.md` is unchanged.
- **MCP release cadence (SEP-3398)** — "Release Cycle Updates", Process SEP,
  **Accepted 14 October 2026**. Specification releases move to a six-month
  cadence, generally the last Tuesday of March and September, each on an
  eight-month cycle with a soft freeze 2.5 months out and Tier 1 SDK betas 1.5
  months out. The release previously targeted for December 2026 moves to **30
  March 2027**. Layer 5 implementers can plan against that date; `2026-07-28`
  remains current until then.
  https://modelcontextprotocol.io/seps/3398-release-cycle-updates
- **MICA** — "Matched Capabilities, Different Behaviors: A Controlled Study of
  MCP and CLI Interfaces for Language Agents" — Shi, Pang, Li (Hong Kong
  Polytechnic University; ICT, Chinese Academy of Sciences) (arXiv:2610.34298,
  25 October 2026). Renders MCP and CLI from one semantic action contract with a
  shared runtime; six models (Qwen3-4B/8B/14B/32B, DeepSeek-v4-Flash,
  Gemini-2.5-Flash) on ALFWorld, WebShop, ScienceWorld. Qwen3-14B: MCP 20.1 vs
  CLI 56.7 on ALFWorld, 64.4 vs 59.5 on WebShop; MCP lowers WebShop
  attempt-level failure for all six models by 1.1-8.9pp; 1,889/2,004 paired
  episodes (94.3%) diverge structurally. DART (commitment-preserving realization
  repair) lifts Gemini-2.5-Flash by +1.5/+9.0 (ALFWorld), +0.8/+4.4 (WebShop),
  +6.7/+5.3 (ScienceWorld) for CLI/MCP and cuts MCP tokens by 27.1k, 11.2k, 4.3k
  per task. Code: https://github.com/ModalityDance/MICA
- **GatewayBench** — "Unified Capability and Security Evaluation Platform for
  MCP Gateways" — Zheng, Chen, Li, Li (arXiv:2610.23449, 16 October 2026). 524
  tasks across six domains; 11,118 real tools from 251 MCP servers; seven
  deployed gateways, flattened vs hierarchical, benign and adversarial tasks.
  Reports substantial, model- and harness-dependent differences in completion,
  efficiency, and attack resilience; no single headline number in the abstract.
- **OS-Helix** — "Unifying GUI Interaction and Code Execution in Native
  Computer-Using Agents" — Yang, Jin, Ding, Wu, Li, Liu, Cheng, Xu, Sun, Sun,
  Qiao (arXiv:2610.22234, 15 October 2026). Single action space for GUI and
  code, SFT then online RL with Step-balanced GSPO; OS-Helix-27B-RL 66.44% on
  OSWorld-Verified. Prompting a code tool into a GUI agent hurt performance in
  the authors' preliminary experiments.
- **CUA-Recovery** — "Benchmarking Error Recovery in Long-Horizon Computer-Use
  Agents" — Hu, Li, Wang, Yang, Li, Wang, Kang, Song, Wang, Hu, Yang, Li, Li,
  Chen (arXiv:2610.27645, 20 October 2026). 2,250 human-verified erroneous
  states over 100 tasks (test) and 8.6K trajectories over 377 tasks (train),
  built with ReRail from MyPCBench; across six agents and six takeover depths,
  Error Awareness Rate at most 44.0%, Pass@3 at most 25.5%. Fine-tuning
  Qwen3.5-35B-A3B raised EAR from 19.9% to 35.2%.
- **AX is the New AEO** — Finder, Elovic, Shalev, Yosef (arXiv:2609.34951, v1 28
  September 2026; v3 6 October 2026). 37,927 agent journeys over 1,056 real
  businesses and four agent harnesses, matched on fame, prior model knowledge,
  and two AEO proxies. Agent-ready businesses were clearly recommended 20% of
  the time against 11% (1.9x); site-built answers got 48.3% of asked facts right
  against 34.3%. Correlational; readiness is the authors' own proprietary
  composite score, and all four authors work for the vendor of that score.
- **Computer-Use Agents for Blind Users** — "Are We There Yet? Assessing
  Computer-Use Agents for Blind Users' Accessible Interaction with Desktop
  Applications" — Kodandaram, Padma Reddy, Bi, Zhou, Ramakrishnan, Ashok
  (arXiv:2609.00524, 1 September 2026). Three-week diary study, 8 blind
  screen-reader users, 1,258 commands across 12 desktop applications, all models
  given screenshots and UI trees. GPT-5 52.5% (95% CI 49.8-55.3), Claude Sonnet
  48.5%, Gemini 2.5 CU 43.9%, UI-TARS 39.8%, Qwen3-VL 37.9%. No with/without
  accessibility-metadata comparison is made.
- **CUA-Universe** — "A Scalable and Dynamic Environment for Hybrid GUI+CLI
  Agents" — Shi, Wang, Fang, Liang, Jin, Zhao, Liu, Chen, Wang
  (arXiv:2609.05374, 4 September 2026). Environment-to-data pipeline over 16
  desktop applications; a post-trained 9B model reaches 40.2% on OSWorld against
  its own GUI-only 23.4%, and 28.69% on OSWorld-MCP against the untuned base
  model's 20.90%. An agent-training result; makes no interface-design claim.
- **Affora** — "Affora: A Design System for Agent-Friendly Interfaces" — Jin Gao
  (arXiv:2609.19125, 16 September 2026). Three controlled studies plus
  evaluation on WebArena's Magento storefront, WebShop, and four independently
  authored applications. Primary set: baseline 46/60, ARIA and structured data
  45/60, `agent.md` 60/60, Affora 60/60. Small and mid-tier models only.
- **Nudge susceptibility in GUI agents** — "A Dual-Process Perspective on Nudge
  Susceptibility in LLM-Based GUI Agents" — Halimeh, Kaltenpoth, Bösch, Müller
  (arXiv:2609.19843, 17 September 2026). 3,600 agents, 21,600 simulations, six
  models (GPT-5.4 and -mini, Gemini 3.5 Flash and 3.1 Flash Lite, Claude Sonnet
  4.6 and Haiku 4.5). Reasoning lowered susceptibility to default nudges and
  raised it to social-influence nudges.
- **OSWorld-Verified results** — the OSWorld maintainers' results file behind
  the leaderboard at osworld-v1.xlang.ai
  (`static/data/osworld_verified_results.xlsx`, last modified 7 August 2026).
  Highest entry 90.19% (Intelligence-Indeed Agent, an agentic framework, 25 July
  2026); highest general model 85.96% (`claude-fable-5[1m]`, 1 August 2026),
  then `claude-opus-5[1m]` at 83.39%. None of the fifteen highest entries lists
  the accessibility tree as an additional input.
- **MCP Skills Extension (SEP-2640)** — Final, merged 13 September 2026;
  extension identifier `io.modelcontextprotocol/skills`. Serves Agent Skills
  over the existing Resources primitive under a `skill://` URI convention, with
  `skills/list` and `skills/get` methods; the skill format and its progressive
  disclosure model are delegated to the Agent Skills specification. SDK
  implementation PRs remained open at merge.
  https://modelcontextprotocol.io/seps/2640-skills-extension
- **Code execution with MCP** — Building more efficient agents (Anthropic,
  Nov 2025)

- **Hybrid Computer Use** — "A Unified Programmatic, Semantic, and Visual
  Interface for General Agents" — Wang, Zhang, Fan, Zhang et al.
  (arXiv:2610.41432, 30 October 2026). With Claude Opus 5: 35.19% binary /
  72.06% partial on OSWorld 2.0 against 31.43% / 68.31% for what the paper
  reports as the official leaderboard result. The OSWorld 2.0 maintainers' page
  still states 20.6% for Opus 4.8 and lists no Opus 5 row (checked 22 November
  2026).
- **When 200 OK Is Not an Answer** — "Silent Fetch Failures in Agentic Web
  Content Acquisition" — Zhang (arXiv:2611.00884, 31 October 2026). 20.9% of
  static HTTP 200 pages lacked main content by automatic labels, 20.0% on the
  reviewed split (CI 13.3–27.7%); counting every 200 as content raises apparent
  citation drift from 5.8% to 21.9%.
- **When Neither Side Confirms** — "Destructive Tool Approval Across MCP Servers
  and Hosts" — Yao, Yang, Wang, Zhou et al. (arXiv:2611.02527, 2 November 2026).
  ~90% of destructive tools in a 1,000-repo sample lack server-side
  confirmation; 32 of 41 hosts/SDKs have no default approval; 60.7% of tool-host
  pairs unapproved by default, 5.4% if every non-read-only tool prompted.
- **What Does "Now" Mean to Your Computer-Use Agent?** — Srinivasan
  (arXiv:2610.39282, 29 October 2026). 0.4% of clicks planned on loaded pages
  went stale vs 17% in the first second; network-idle waiting cut this to 0.46%
  at a median 1.24 s. The 52% layout-shift figure is a self-described
  unvalidated proxy.
- **Back to Basics (MiniWeb)** — "A Skill-Centric Approach to Generalist Web
  Agents" — Pham-Dinh, Ishmam, Yupanqui, Joarder et al. (arXiv:2610.35823, 26
  October 2026). No open-weight agent solved more than 24% of drag-and-gesture
  instances.
- **Baya** — "Securing Web Agents with the Compile-Then-Execute Paradigm" —
  Chow, Zhu, Venuto, Alharbi et al. (arXiv:2611.06039, 4 November 2026). 581
  WebArena Verified tasks: 77.8% utility vs 66.7% (API-enabled ReAct) and 55.1%
  (browser-only); WASP attack success 0% vs 16.2% and 25.5%.
- **WebArena-Pro** — "A Heterogeneous, Multimodal, Reproducible Benchmark for
  Web Agents" — Kerboua, Zadeh, Lù, Qi et al. (arXiv:2611.17955, 13 November
  2026; NeurIPS 2026 Datasets & Benchmarks). 300 tasks, 20 self-hosted apps,
  audio and video as core observations; best 62.3%, strongest generic-agent
  configuration 30.3%. Cite the arXiv v1 figures only; listing pages show a
  different top score.
- **Trained on What Screen Readers Cannot Read** — "Accessibility Debt in the
  GUI Corpora Behind Computer-Use Agents" — Kraishan, Jitkajornwanich
  (arXiv:2611.16107, 11 November 2026). Screen-reader label coverage 17.74% in
  Rico, 57.27% in AndroidControl. Android only; bears on Layer 2 by analogy.
- **Benchmarking Web Agent Defenses Against Adaptive Visual Prompt Injection** —
  Zhang, Zhong, Dai, Sun, Tao (arXiv:2611.29268, 22 November 2026). 360 webpage
  instances, 6 hijack strategies, 10 real-world websites; 10 computer-use and 11
  browser-use defense configurations; average attack success 91.87% and 91.99%
  respectively.
- **Can Browser Agents Detect Accessibility Issues?** — "An Interaction-Aware
  Benchmark for Web Accessibility Testing" — Chen, Dong, Qiao, Qin, Lin,
  Rajmohan (arXiv:2611.35506, 26 November 2026). 686 executable task definitions
  across Shopping, Shopping Admin, GitLab and Reddit. No headline score in the
  abstract.
- **MCP Extension Lifecycle (SEP-3392)** — Process, Final; merged 29
  October 2026. Four stages signalled by directory path: Experimental, Beta,
  Stable, Core; Beta may not be skipped without a recorded Core Maintainer vote.
  https://modelcontextprotocol.io/seps/3392-extension-lifecycle
- **MCP Events Extension (SEP-3415)** — Extensions Track, Final; merged 19
  November 2026; identifier `io.modelcontextprotocol/events`. Event types via
  `events/list`; delivery by `events/poll`, `events/stream`, or webhook
  (`events/subscribe`).
  https://modelcontextprotocol.io/seps/3415-events-extension
- **WebMCP, late November 2026** (retrieved 30 November 2026; header then read
  29 November 2026): the `RegisteredTool` dictionary was replaced by a `Tool`
  interface keyed by a per-tool UUID (PR #348, 19 November); `inputSchema` and
  `annotations` are `null` when absent and a `Tool` is not serializable. The
  repository now links the `@w3c/webmcp-polyfill` npm package (PR #387, 23
  November); native browser support is still needed to reach an agent.
- **WebMCP, December 2026** — On 10 December 2026 `implementation-status.md`
  added **Opera**: "WebMCP is supported in Opera AI (Opera One, Opera GX, and
  Opera Air) and Neon Chat (Opera Neon)" (PR #412), alongside an Opera blog post
  of the same date calling itself the first browser company to ship it. The
  file's other rows are as of 12 November (Chrome 149 and Edge 150 origin
  trials; Brave Leo default as of 1.102.2). Retrieved 14 December 2026.
- **WebMCP, late December 2026** (retrieved 26 December 2026; header then read
  24 December 2026): `ToolManager`, exposed as `window.toolManager`, took over
  `registerTool()` (PR #416, 14 December); `executeTool()` became
  `Tool.execute()` (PR #420, 18 December); `ToolSource` replaced `getTools()`
  and `Document.modelContext` (PR #435, 23 December). `readOnlyHint`,
  `consequentialHint`, `untrustedContentHint` and `debugging` became
  `effectHint`, `outputTrustHint` and `audienceHint` (PR #407). The `tools`
  permissions policy was removed; the new `tool-composition` policy "does not
  gate any of the APIs in this specification" (PR #433). `toolactivated` and
  `toolcancel` were removed (PR #438), and `exposedTo` became `exposedToOrigins`
  (PR #439, 24 December).
- **WebMCP, 29 December 2026** (retrieved 31 December 2026; header then read 29
  December 2026): `registerTool()` now takes one `ToolManagerTool` dictionary.
  `signal`, `exposedToOrigins` and `composedUnderAncestorOrigins` moved into it
  from a separate options argument (PR #445). Chrome's imperative API guide
  (last updated 26 November 2026) still documents `document.modelContext`. On 11
  December 2026 the Chrome team asked to extend the origin trial of the "old"
  API to Chrome 166, planning to ship the new one before then. No approval was
  visible in the copy of the thread checked.
  https://www.mail-archive.com/blink-dev@chromium.org/msg18165.html
- **WebArena-Drift** — "When Knowledge Goes Stale: Evaluating and Repairing
  Externalized Knowledge in GUI Agents under Environment Drift" — An, Im, Hwang
  (arXiv:2612.11614, 7 December 2026). Controlled UI and workflow drift with
  task feasibility preserved; roughly one quarter of pre-drift memory entries
  judged stale. The proposed MemoryRepair reduces the stale share.
- **MCP-Web** — "Effortlessly Exposing Frontend State, Actions, and UIs as Tools
  to AI Agents at Scale" — Lekschas, Reif (arXiv:2612.19621, 12 December 2026).
  Generates agent tools from a web app's declarative state schema. Over 4,320
  generations on three visualization grammars, one JSON or code tool reached
  similar quality with full documentation, while many small tools averaged 9-19x
  more tokens than one program calling them.
- **LexBench-Web-Fetch** — "A Live-Web Content Acquisition Benchmark for
  Agent-Oriented Browsers and Web Tools" — Mai, Bian, Mi, Liang
  (arXiv:2612.28703, 17 December 2026). 532 tasks, eight categories, five
  browser-based configurations. No headline score in the abstract.
- **WebRelay / LH-LiveWeb** — "Plan-First Synthesis of Verifiable Long-Horizon
  Tasks for Browser Agents" — Xu, Peng, Guo, Lin et al. (arXiv:2612.02298, v1 1
  December 2026, v2 4 December 2026). 100 human-audited live-web tasks; seven
  frontier models reach 45.0% to 70.0% strict success, averaging 56.7%.
  Answer-only grading overstates performance by 18 to 33 percentage points.
- **H²WA** — "Helpful to the User, Harmless to Others? A Live-Service Benchmark
  for Helpful and Harmless Web Agents When the Two Conflict" — Byun, Wi, Kim
  (arXiv:2612.39754, v1 23 December 2026, v2 24 December 2026). 283 tasks on 15
  live websites. With the operator's policy in the system prompt, even the best
  of ten models misses it in about one of three such requests.
- **Remote MCP Endpoints After the Stateless Revision** — "Compatibility and
  Protocol-Era Transitions" — Wang, Zhu, Chen, Wang (arXiv:2611.41880, 30
  November 2026). 1,000 registry entries probed on 24 October and 24
  November 2026. Legacy-only share among era-observable entries: 0.797, then
  0.729.
- **The Name Is Not the Tool** — "Measuring Stale Authority in the Model Context
  Protocol" — Luo, Zhang, Zhou, Yolland et al. (arXiv:2612.25397, 15 December
  2026). Hosts often store an approval under a tool's name. In more than a
  quarter of logged tool-list changes, the new definition accepts an argument
  the approved one would have rejected.
- **Beyond Markup** — "Interactivity-Aware DOM Filtering for LLM-Based Web
  Agents" — Schiepanski, Shulitski (arXiv:2612.38033, 22 December 2026). On 42
  WebArena tasks and three models, filtered snapshots averaged 56% and 54%
  smaller, with 60.3% success against 57.1% unfiltered. The success difference
  is not statistically significant.
- **openJiuwen** — "Towards Hyper Agents for Long-Horizon Computer Use: Harness
  Mechanisms in openJiuwen" — Yu, Zhang, Chia, Huang et al. (arXiv:2611.36988,
  27 November 2026). Self-reported 93.5% on OSWorld-Verified, which the paper
  puts 3.3 points above the strongest leaderboard entry.
- **NOCA** — "NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer
  Use" — Li, Pillai, Nayak, Chen et al. (arXiv:2612.29645, 17 December 2026).
  Self-reported 44.4% full success and 83.0% mean partial score on the 108 tasks
  of OSWorld 2.1. The maintainers released `osworld-v2.1` on 16 September 2026
  as "a new bug-fix release" with updated tasks, assets and mocked websites.
  They define comparability by release, so the figure is not compared with the
  2.0 scores above. https://github.com/xlang-ai/OSWorld-V2
- **When AI Agents Fall Short** — "Evaluating Computer-Use Agents for Nonvisual
  Interaction" — Kodandaram, Padma Reddy, Bi, Zhou, Ramakrishnan, Ashok
  (arXiv:2612.07780, 4 December 2026). Same authors, participant count, command
  count and 52.5% result as **Computer-Use Agents for Blind Users** above, so it
  is not counted as independent evidence. It adds that the best agent's
  partially completed attempts achieved 68.3% of required steps on average.
- **WebVariants** — "Same Website, Different Implementations: Rethinking
  Robustness of Web Agents" — Kang, Kim (arXiv:2612.43324, 27 December 2026;
  accepted to ICLR 2027). Nine websites derived from WebArena-Infinity, five
  implementations each, 228 shared tasks, 1,140 task-environment instances. Up
  to 50% of pairwise agent rankings reverse between implementations.
- **CUAnything** — "Turning Programmatic Workflows into Computer-Use
  Environments" — Wang, Xing, Liu, Shi (arXiv:2612.02927, 2 December 2026). 600
  AutomationBench workflows and 246 OfficeQA questions rebuilt as graphical
  workbenches; DeepSeek V4.1 Flash completes 56.17% of the 600 workflows through
  the API and 9.17% through the GUI.

---

## License

Licensed under the Apache License 2.0. See [LICENSE](LICENSE) for full details.

---

## Author

**Joel Goldfoot** Design Leader | AI + Human-Agent Interaction Researcher

[joel@goldfoot.com](mailto:joel@goldfoot.com)
[linkedin.com/in/goldfoot](https://linkedin.com/in/goldfoot)
[bimodal.design](https://bimodal.design)

---

**BiModal Design** — Designing for the full agent capability spectrum.
