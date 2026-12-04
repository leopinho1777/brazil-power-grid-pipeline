# Ingest the balance and per-plant datasets from 2021

To compare generation mix with load, we ingest two ONS datasets from 2021 onward: `balanco_energia_subsistema_ho` (load, generation and net interchange per subsystem) and `geracao_usina_2_ho` (generation per plant, with fuel). The balance data alone would answer the question but cannot separate biomass from other thermal generation, so the per-plant data provides that detail.

## Considered Options

- **`curva-carga-ho`**: dropped, because the balance data already carries load.
- **Balance data only**: rejected, no fuel breakdown and too little volume to be useful practice.
- **Full history**: rejected, more volume and older files for little extra value.

## Consequences

Per-plant sums are cross-checked against the balance data, and totals computed from the four subsystems are cross-checked against ONS's `SIN` row.
