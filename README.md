# Metamodel-Driven UI/UX Ontology

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![validate](https://github.com/KingLeoJr/ontology/actions/workflows/validate.yml/badge.svg)](https://github.com/KingLeoJr/ontology/actions/workflows/validate.yml)

A metamodel-driven ontology for UI/UX design: describe any UI entity as a `TypeDescriptor` (states, transitions, views, actions, fields) and a generic renderer builds the screen from it.

**[Read the ontology →](ontology/ui-ux-ontology.md)**

---

## What this is

- **Ontology** — 67 classes · 42 properties · 15+ tokens · 20 components · 40 glyphs
- **Evolvable** — metamodel contract lets new entity types appear in UI without frontend code

## Structure

| Path | Content |
|---|---|
| `ontology/` | The ontology itself (canonical, v2.0) |
| `schemas/` | JSON Schema for the metamodel contract |
| `examples/` | Reference `TypeDescriptor` instances |

## How it works

Backend exposes:

```
GET /v1/metamodel/types       → TypeDescriptor[]
GET /v1/metamodel/types/{id}  → TypeDescriptor
```

Frontend renders from the descriptor. Add a new entity type on the backend → it appears in the UI at next refresh. **No frontend code change.**

## Why "metamodel-driven"

Static UIs break when the domain evolves. This ontology specifies every UI element as data derived from a server-exposed type registry. The frontend is a **renderer**, not an author of screens. New node type, new field, new state — all appear without touching React.

## Citation

```bibtex
@misc{metamodel-driven-ui-ux-ontology,
  title  = {Metamodel-Driven UI/UX Ontology},
  author = {Leo},
  year   = {2026},
  url    = {https://github.com/KingLeoJr/ontology},
  note   = {v2.0}
}
```

## License

[CC-BY-4.0](LICENSE).
