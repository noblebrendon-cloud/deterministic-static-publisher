# deterministic-static-publisher
A deterministic, multi-target static publishing architecture built around a single canonical specification.
# Deterministic Static Publisher

## What This Is
This repository describes and demonstrates a **deterministic, multi-target static publishing architecture**.

The core idea is simple:
**a single, human-edited canonical specification** is compiled into multiple presentation artifacts — books, websites, documents, or other outputs — without ambiguity, runtime state, or hidden logic.

This is not a framework, a CMS, or a platform.
It is a pattern, implemented minimally, designed to stay sane as it scales.

## What This Is Not
This is not:
- a CMS
- a dynamic backend
- an AI content generator
- a marketing automation platform

Those can be layered later.
They are intentionally excluded here.

## The Core Idea
- One canonical source of truth
- Explicit templates
- Deterministic builds
- Multiple outputs from the same spec

Change the spec.
Re-run the compiler.
Observe predictable results.

## The Architecture (Layers)

**Layer 1 — Canonical Source**  
YAML specification  
- human-edited  
- versioned  
- authoritative  

**Layer 2 — Content Artifacts**  
Generated files such as:
- book.md
- cover text
- letters
- excerpts

**Layer 3 — Presentation Artifacts**  
Format-specific outputs:
- static HTML
- PDFs / EPUBs
- print layouts

**Layer 4 — Distribution (Optional)**  
- GitHub Pages
- zip bundles
- release tags

Each layer is deterministic.
Each layer can be extended independently.

## Minimal Working Example
This repository includes:
- a single YAML spec
- a small renderer
- explicit templates
- generated outputs

The example is intentionally small.

## Current Capabilities (v1)
- YAML-based canonical spec
- Template-driven generation
- Deterministic output
- Book-oriented example
- Static, local-first execution

## Roadmap (Intentional, Not Promised)
- Additional output targets (static websites)
- Content-type generalization (music, merch, whitepapers)
- Additional template sets
- Optional publishing helpers

These extend the system without changing its core.

## Philosophy & Constraints
- Single source of truth
- Explicit templates over implicit logic
- Static by default
- Human intent remains primary
- Complexity must justify itself

If a feature compromises determinism, it does not belong here.

## License
MIT
## Status
“This repository documents an architecture, not a finished product.”
v1.0-architecture
