# dataDecisions.ai

**Deterministic physics validation for the built world, open waters, and financial markets.**

We build infrastructure that applies physical-law constraints to digital telemetry claims — catching impossible data before it reaches decisions. Our core engine is open source; domain implementations are commercial.

---

## Products

### Sentient Grid

High-throughput telemetry integrity engine. Ingests sensor data, validates it against deterministic physical models, and outputs confidence-scored JSON via a DaaS API.

| Repository | Description | Licence |
|---|---|---|
| [sentient-grid-core](https://github.com/dataDecisionsai/sentient-grid-core) | Domain-agnostic WASM physics engine, ActorState, H3 cells, DaaS schema | AGPL-3.0 |
| sentient-grid-built-env | Built Environment vertical — thermodynamics, moisture, ventilation | Proprietary |
| sentient-grid-maritime | Maritime vertical — vessel physics, AIS validation | Proprietary |
| sentient-grid-financial | Financial Markets vertical — latency forensics, manipulation detection | Proprietary |

### Helm

*Coming soon*

### DataLineague

*Coming soon*

---

## Architecture

```
            ┌─────────────────────────────────────────────┐
            │         sentient-grid-core  [AGPL]          │
            │   WASM Engine  ·  ActorState  ·  H3 Cells   │
            │         DaaS Output  ·  Ingest API          │
            └──────────┬──────────────┬───────────────────┘
                       │              │
          ┌────────────┴──┐    ┌──────┴──────────┐
          │  Intelligence │    │  Domain Verticals│
          │  Layer (moat) │    │  [Proprietary]   │
          │               │    │                  │
          │ Actor Context │    │ Built Environment│
          │ Cell Intel    │    │ Maritime         │
          │ Expert Network│    │ Financial Markets│
          └───────────────┘    └─────────────────┘
```

## Links

- **Website:** [datadecisions.ai](https://datadecisions.ai)
- **Core Engine:** [sentient-grid-core](https://github.com/dataDecisionsai/sentient-grid-core) (open source, AGPL-3.0)
