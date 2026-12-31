# Documentation Drift

Living record of **genuine, unresolved** cross-artifact inconsistencies. Per
[AGENTS.md](AGENTS.md#documentation-drift-reports), this file is overwritten
each run and lists only real contradictions — not acceptable contextual
variations.

_Last reviewed: 2026-12-31 (the OSWorld 2.1 and WebMCP items; the two open items
below are carried forward from 2026-08-03 without re-checking)_

## Open

### [DRIFT] Implementation guide teaches deprecated MCP features

`docs/whitepaper.md` (§ MCP primitives) records that Roots, Sampling, and
Logging are Deprecated as of `2026-07-28`, while `docs/implementation-guide.md`
Pattern 11 teaches Sampling and Roots as a forward-looking pattern. The
2026-08-03 scan added a deprecation caveat to Pattern 11, but did not rewrite
the pattern itself — that is an authoring decision.
`examples/mcp-client-capabilities.md` and
`docs/proposals/015-mcp-client-capabilities.md` carry the same assumption and
were left untouched. **Decision needed:** migrate these to the Multi Round-Trip
Requests pattern, or mark them as legacy for the deprecation window.

### [QUESTION] Maturity Levels vs. Certification Tiers

Two compliance models coexist without a cross-reference:

- **README.md** — Maturity Levels 0–4, defined by which Defense-in-Depth layers
  are implemented (Infrastructure Ready → Agent-Native).
- **docs/whitepaper.md** — Certification Tiers, defined by audit score (90%+
  Certified, 75–89% Advanced, 60–74% Foundational, <60% At Risk).

These measure different things (architecture implemented vs. score achieved) and
can legitimately coexist, but neither doc references the other. **Decision
needed:** add a sentence linking the two models, or leave them independent.

## Resolved this cycle

- **[DRIFT] OSWorld 2.1** — README and whitepaper said no maintainer description
  of OSWorld 2.1 had been found. The maintainers' repository has one, dated 16
  September 2026. Both now cite it.
- **[DRIFT] WebMCP origin trial API** — README and whitepaper said the pages
  checked did not show which API Chrome documents. Chrome's imperative API guide
  shows `document.modelContext`. Both now say so, next to the draft's
  `window.toolManager`.

### Resolved in earlier cycles

- **[QUESTION] MCP discovery pattern (`application/mcp+json`)** — the README
  snippet and whitepaper §8.2 now label the `<link>` element as this framework's
  own non-standard hint, and name MCP Server Cards (SEP-2127) as the standard
  mechanism.
- **[DRIFT] WebMCP entry point** — README and whitepaper described
  `document.modelContext` as the current API. The draft replaced it with
  `window.toolManager` in December 2026. Current-state text updated; dated
  history kept, with a pointer to what replaced it.
- **[DRIFT] November findings under "Development Setup"** — README research
  findings sat below the install commands. They now have their own heading.

- **[DRIFT] package.json description** — used the obsolete binary framing
  ("dual-mode interfaces … for both humans and AI agents"). Updated to the v3.0
  agent-capability-spectrum description.
- **[DRIFT] Maturity level names in `__tests__/setup.test.js`** — defined levels
  1–3 as "Basic Accessibility / Semantic Stability / Agent-Tested",
  contradicting the canonical docs. Corrected to "Semantically Accessible /
  Data-Rich / API-Enabled".

### Resolved earlier

- **[DRIFT] Citation years** — README cited Operator and Project Mariner as
  2026; whitepaper cited 2025. Operator launched Jan 2025 and Mariner was
  announced Dec 2024, so 2025 is correct. Fixed in README.

## Reviewed — acceptable variation (no action)

- **Quick Start uses `node tools/validators/...` vs. the `bmd-validate` bin
  alias** — intentional: the README targets repo cloners; the bin aliases serve
  installed-package users. Both are valid.
- **`role="main"` / `role="navigation"` in the README snippet vs. omitted in
  `examples/ssr-pass-example.html`** — both correct; the example relies on
  native HTML5 landmark semantics, which is acceptable.
- **`data-agent-*` prominence** — the README's three-layer table and the
  whitepaper's Layer 2/3 principles are consistent; emphasis differs by document
  purpose.
