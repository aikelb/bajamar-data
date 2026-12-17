# Bajamar open data

The tide and beach data used by the Bajamar iOS app for the Canary Islands, published openly under the same licences as its sources.

Each release is tagged `catalogue-<first 12 hex of the catalogue version>`. The files in a release are byte-identical to what that version of the app bundles and what the Bajamar API serves.

## Contents

| Path | What | Licence |
|---|---|---|
| `tides/canary-stations.json` | Harmonic constants per tide station: datum, timezone, 32 constituents (amplitude in m, phase in degrees) | [CC BY 4.0](tides/LICENSE) |
| `tides/neaps-stations.bin` | The same stations in the binary format the app bundles (NEAP v1) | [CC BY 4.0](tides/LICENSE) |
| `beaches/canary-localities.json` | Beach catalogue: id, name, area, coordinates, linked tide station | [ODbL 1.0](beaches/LICENSE) |
| `provenance.json` | Per-station source, licence, original attribution, modifications, datum reference, which beaches use it | CC BY 4.0 |
| `ATTRIBUTION.md` | Human-readable credits generated from `provenance.json` | — |
| `VERSION` | The catalogue version (SHA-256) | — |

## Sources

- **EOT20** global ocean tide model (Hart-Davis et al. 2021, [doi:10.17882/79489](https://doi.org/10.17882/79489)), CC BY 4.0, sampled at each beach. Most beaches use these `model-eot20-*` stations. EOT20 has a ~1/8° grid, so it can't resolve individual coves or harbour structures.
- **TICON-4** tide-gauge constants (Hart-Davis, Dettmering & Seitz 2025, [doi:10.17882/109129](https://doi.org/10.17882/109129)) via the [Slackwater database](https://github.com/openwatersio/slackwater-database). Only CC BY 4.0 gauges with commercial use allowed are used. The original gauge operators (UHSLC, IEO-CSIC) are credited per station in `ATTRIBUTION.md`.
- **OpenStreetMap** beach locations, © OpenStreetMap contributors, ODbL 1.0, plus some hand-placed Gran Canaria beach points.

Every change made to the source data is described per station in `provenance.json` (`modified`). In short:
- EOT20 constituents are interpolated to each beach and converted from cm to m.
- Model datums are a computed lowest astronomical tide, not a surveyed chart datum.
- Gauge constituents are reordered, and their datums are computed as MSL − LAT.

## Predicting a tide

```
height(t) = datum + Σ f·A·cos(V + u − g)
```

A and g are each constituent's amplitude and phase (Greenwich lag, in degrees). f, V and u are the usual nodal and astronomical arguments. Heights are in metres above the station datum. Times are UTC. Each station's `timezone` is only used for display.

**Not for navigation.** These are astronomical predictions from a global model or distant gauges. They ignore weather, surge and local effects.

## Licence

- Tide data (`tides/`, `provenance.json`): [Creative Commons Attribution 4.0](tides/LICENSE). Credit the original sources listed in `ATTRIBUTION.md` and Bajamar, and state your own changes.
- Beach catalogue (`beaches/`): [Open Database License 1.0](beaches/LICENSE). If you publicly use an adapted version, you must share it under ODbL.
