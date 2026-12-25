---
name: infrasys-data-models
description: 'Design, implement, validate, review or optimize Python power system data models built on infrasys. Use for Component hierarchies, Pydantic schemas and units, System relationships, supplemental attributes, time series, persistence, and bulk parsers or exporters including R2X ReEDS, Sienna and PLEXOS. Not for solver formulation or running studies alone.'
---

# Build power system models with infrasys

First identify the input format, required queries, round-trip target, entity counts and profile sizes. Inspect the lockfile, installed classes and any project wrapper around `System`. **Check the source revision, not just the version string.** The inspected development tree and published 1.2.1 differ in identifiers, stores and batching.

Use [repository patterns](references/repo-patterns.md) for the compatibility table, concrete hierarchies and adapter examples. Treat the R2X packages as design precedents, not interchangeable APIs.

## 1. Core infrasys modeling principles

| If the data... | Choose | Example |
|---|---|---|
| Has independent identity, is queried by type/name or is a topology endpoint | `Component` registered with `System` | Bus, line, generator, region, reserve product |
| Enriches one or many existing owners and needs a separate association | `SupplementalAttribute` | Shared outage assumption or emissions record |
| Has no independent lifecycle and belongs to one value | Nested Pydantic `BaseModel` | Directional limits, ramp pair, cost parameters |
| Varies by timestamp or forecast window | Attached time series | Demand MW, availability fraction, reserve requirement |

- Inherit only for an **is-a** relationship with substitutable fields and behavior. Put shared invariants on the narrowest common base. Use a tool-specific subclass only when it changes the domain contract, not just a column spelling.
- Compose **has-a** relationships. A generator references a bus; it is not a bus. If a connection has its own limits, state or profile, give it a typed component rather than hiding it in a dictionary.
- Before choosing a hierarchy, list the queries it must support. ReEDS storage participates in generator queries; Sienna storage is a sibling of generation. Do not assume one convention universally.

## 2. Schema design, typing & validation

- Use concrete types, `StrEnum` for closed codes and explicit units. For plain floats use names like `rating_mva`. In an existing `HasUnits` model, follow its `Annotated`/`Unit` declarations. Specify base MVA, voltage base and sign for per-unit conversion. Convert exactly once; test a non-unit base.
- Distinguish required, nullable and omitted: `float | None` still needs a value; `float | None = None` permits omission. Zero capacity is not missing capacity. Use `Field(default_factory=list)` for owned mutable lists. Keep unknown source codes visible as validation errors unless the schema defines a fallback.
- Preserve the inherited configuration: extra fields forbidden, defaults and assignments validated, enum members retained. The component name is frozen; do not mutate identity or bypass validation. In-place list edits are not field assignments. Prefer immutable value objects or validated replacement.

| Validation scope | Put it here |
|---|---|
| One field | `Field(ge=0, allow_inf_nan=False)` for finite nonnegative MW; `@field_validator` for a field-specific rule |
| Related fields | `@model_validator(mode="after")` for minimum <= maximum, or SOC within energy bounds; return `self` |
| Whole system | After linking, check unique external keys, canonical endpoints, allowed islands, reserve eligibility, profile coverage and consistent bases |

Test a valid case, a boundary and a rejected example per invariant. Include source row/key in parser errors. Never turn rejected rows into a silently smaller grid.

## 3. Component relationships & system structure

1. Resolve external keys once. Register areas/regions, then buses, then injections and branches. Pass the same registered object into every reference. Default `auto_add_composed_components=False` exposes missing dependencies; enabling it does not deduplicate source objects by name.
2. Use direct typed fields such as `bus: Bus`, `from_bus: Bus`, `to_bus: Bus` or a shared arc. Keep object references acyclic even when the **electrical network** has loops. Do not maintain a reverse generator list on the bus.
3. Query `system.list_parent_components(bus, Generator)` for generators referencing a bus and `system.list_child_components(generator, Bus)` for the reverse. After reassigning references to registered objects, call `system.rebuild_component_associations()` once and check old and new endpoints.
4. Attach extra metadata with `system.add_supplemental_attribute(owner, attribute)`. Reuse the same instance only for genuinely shared data. Do not assume component references buried in attributes, nested models or arbitrary mappings round-trip as canonical objects.
5. Define persisted classes at module scope in importable packages. Round-trip the **system**, not individual model dumps. Test identity with `is`, not just equal names.

## 4. Time series design & storage

- Choose `SingleTimeSeries` for a regular grid, `NonSequentialTimeSeries` for explicit irregular timestamps, and `Deterministic` for forecast windows where supported. Verify the selected store can write and retrieve that type. Do not flatten overlapping forecasts into one chronological trace.
- Require at least two samples for regular and irregular series. Validate timestamps, ordering, resolution, timezone/DST policy, leap days, horizon and gaps before attachment. Distinguish MW from a normalized multiplier. For resampling, check energy using interval durations.
- Register owners first. Attach one profile to multiple owners with `system.add_time_series(profile, *owners, scenario="base")` only when values, units, alignment and meaning match. Keep device-specific capacity on the device. Equal arrays created independently need not be deduplicated.
- Use JSON-compatible features to distinguish scenarios. Inspect `list_time_series_metadata` with the intended type before loading arrays. Query by owner, name, type and features; request `start_time` and `length` for a regular slice. Check the first and last timestamps and values.
- Choose the backend from the [revision matrix](references/repo-patterns.md#core-compatibility). Benchmark the actual access pattern: many short reads, full-year sequential export or repeated forecast windows. SQLite metadata is not a replacement for the numeric store.

## 5. Performance & memory guidelines

| Hot path | Action and reason |
|---|---|
| Parsing | Project needed columns, normalize units and group rows before constructing objects. Validate once with the constructor or `model_validate`, not both. An extra 10 microseconds per object costs 1 second at 100,000 objects. |
| Registration | Resolve dependencies first, then use `system.add_components(*batch)` in bounded batches. This amortizes association writes, not per-object checks. Preflight duplicates; do not assume atomic rollback of component additions. |
| Lookups | Use `get_component(ConcreteType, name)` for a unique exact match. Use `list_components_by_name` for ambiguous names and resolve explicitly. `get_components(..., filter_func=...)` still visits candidates. For repeated joins, index once by external key, preserving one-to-many matches. |
| Profiles | 100,000 independent hourly float64 profiles for 8,760 hours require 7.008 GB of raw values alone. Share identical profiles, stream distinct ones in bounded groups, and release parser caches after linking. Avoid expanding arrays into Python lists for JSON. |
| Persistence | Use `system.to_json(path)` and `System.from_json(path)`. Keep the JSON and companion directory together. Close systems before moving files. Measure write, reopen and first array read separately; opening metadata is not reading all data. |

Keep `model_construct` off untrusted inputs: it skips validation and nested conversion. Only consider it after profiling a proven bottleneck on already typed, validated records. Compare against the validated path for defaults, enums, units, references, rejected inputs and serialized output. Keep the validated path if the gain is negligible.

Benchmark a small correctness fixture and a representative large case with fixed component counts, time steps and sharing ratio. Record versions, backend, batch size, median elapsed time per phase over repeated runs, peak process RSS and total artifact bytes. Separate cold and warm reads. Compare at 1x and 2x size; investigate near-4x time for a simple join. Require identical counts, associations, units and numerical checks before accepting a speedup.

## 6. Parser & exporter separation

Keep a mapping contract: `external key | source field/unit | conversion | model field/unit | missing policy | reverse mapping or loss`.

- **Parser:** decode CSV/XML/JSON or Julia metadata, normalize and validate records, register independent objects, resolve edges, attach attributes and profiles, then audit counts. Reject unresolved keys with context. Keep file handles, raw frames and lookup caches outside model instances.
- **Model:** retain typed domain facts and necessary provenance. Keep reader-specific aliases at the boundary unless preserving the external schema is the model's purpose. Never put database writes or system scans in field validators.
- **Exporter:** traverse the validated graph, map identities and units to destination conventions, batch writes and emit profile references. Do not mutate the source system for formatting. Report unsupported fields and lossy aggregation.
- **Acceptance:** re-import a small export and compare endpoint direction, reserve membership, MW/MWh totals, profile features and sample values. Test native persistence separately from interchange: a successful `from_json` does not validate a Sienna or PLEXOS export.

## 7. Do's, don'ts & code templates

Run these blocks in order. `Bus`, `Generator` and `ZoneTag` are example application classes, not library exports.

```python
from datetime import datetime, timedelta
from pathlib import Path
from tempfile import TemporaryDirectory

from infrasys import Component, SingleTimeSeries, SupplementalAttribute, System
from pydantic import Field


class Bus(Component):
    pass


class Generator(Component):
    bus: Bus
    capacity_mw: float = Field(ge=0, allow_inf_nan=False)


class ZoneTag(SupplementalAttribute):
    code: str
```

```python
with TemporaryDirectory() as folder:
    path = Path(folder) / "grid.json"
    with System(name="demo") as system:
        bus = Bus(name="B1")
        system.add_component(bus)
        # Bad: Generator(name="G1", bus=Bus(name="B1"), capacity_mw=20)
        g1 = Generator(name="G1", bus=bus, capacity_mw=20)
        g2 = Generator(name="G2", bus=bus, capacity_mw=30)
        system.add_components(g1, g2)
        system.add_supplemental_attribute(bus, ZoneTag(code="N"))
        # Bad in a loop: next(b for b in system.get_components(Bus) if b.name == "B1")
        assert system.get_component(Bus, "B1") is bus
        assert len(system.list_parent_components(bus, Generator)) == 2

        profile = SingleTimeSeries.from_array(
            data=[0.5, 0.9, 1.0], name="availability",
            initial_timestamp=datetime(2030, 1, 1), resolution=timedelta(hours=1),
        )
        # Bad: construct and store a separate identical array for each owner.
        system.add_time_series(profile, g1, g2, scenario="base")
        system.to_json(path)

    with System.from_json(path) as restored:
        bus = restored.get_component(Bus, "B1")
        assert restored.get_supplemental_attributes_with_component(bus, ZoneTag)[0].code == "N"
        for name in ("G1", "G2"):
            gen = restored.get_component(Generator, name)
            assert gen.bus is bus
            series = restored.get_time_series(gen, name="availability", scenario="base")
            assert list(series.data) == [0.5, 0.9, 1.0]
```

- [ ] Reuse canonical endpoints; do not join by a display label alone.
- [ ] Test missing, zero and invalid values; do not treat `None` as zero.
- [ ] Compare graph and profile contents after reload; do not stop at file existence.
- [ ] Report timings and peak memory with workload sizes; do not claim speedups from API names alone.
