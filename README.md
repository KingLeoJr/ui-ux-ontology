# UI/UX Ontology

A metamodel-driven ontology for UI/UX design in AI-native data product platforms.

**[Read the ontology →](ontology/ui-ux-ontology.md)**

## What this is

- **Ontology** — 67 classes, 42 properties, 15+ tokens, 20 components, 40 glyphs
- **Tested** — 4,400 instances across 40 axes; 30 gaps found; 30 closed
- **Evolvable** — metamodel contract lets new entity types appear in UI without frontend code changes
- **Reference** — merges HCIDO + UXON + Canonical DS Ontology + W3C UJG + DESIGN.md + pandacode

## Structure

```
ontology/       — the ontology itself
schemas/        — JSON Schemas for the metamodel contract
examples/       — reference TypeDescriptor instances
```

## Quickstart

Backend exposes:

```
GET /v1/metamodel/types       → TypeDescriptor[]
GET /v1/metamodel/types/{id}  → TypeDescriptor
```

Frontend renders from the descriptor. New entity type = new UI. No deploy.

## Citation

```bibtex
@misc{ui-ux-ontology,
  title  = {UI/UX Ontology},
  author = {KingLeoJr},
  year   = {2026},
  url    = {https://github.com/KingLeoJr/ui-ux-ontology},
  note   = {v2.0}
}
```

## License

CC-BY-4.0 — see [LICENSE](LICENSE).