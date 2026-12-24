---
name: gat-plexos
description: "Use when: writing, reviewing, debugging, or documenting Python with nlr-gat 0.1.1 against PLEXOS Solution.zip or plexos2duckdb-converted .duckdb results; loading ZIP-backed scenarios, discovering report tables, querying generation/load/flow data, exporting CSVs, computing analytics, registering category maps or palettes, and producing plots. Uses only verified public GAT APIs."
argument-hint: "Provide the PLEXOS Solution.zip or .duckdb path, desired analysis, and output requirements."
user-invocable: false
---

# GAT 0.1.1 For PLEXOS Solution.zip

This skill applies to the installed `nlr-gat 0.1.1` ZIP/DuckDB backend. It replaces legacy guidance based on H5PLEXOS `.h5` files, `PlexosScenario`, and `scenario.plot`.

## Mandatory Preflight

Run this before a script imports ZIP-backed GAT functionality:

```bash
uv run python - <<'PY'
import importlib.metadata
import importlib.util

print("nlr-gat", importlib.metadata.version("nlr-gat"))
for package in ("duckdb", "plexos2duckdb", "matplotlib"):
    print(f"{package}:", "available" if importlib.util.find_spec(package) else "missing")
PY
```

- `duckdb` is required for the ZIP backend.
- `plexos2duckdb` is required when the input is `.zip`; it is not required for an existing `.duckdb` conversion.
- `matplotlib` is required before importing `gat.quickplots`. This workspace's base `nlr-gat` installation does not declare it, so explain the missing dependency and obtain approval before changing project dependencies.
- Use `uv run`, which selects this repository's `.venv`.

## Public ZIP Workflow

Use this normal path for a PLEXOS `Solution.zip` or converted `.duckdb`:

```python
from gat.scenario import Scenario

scenario = Scenario.from_plexos_duckdb(
    solution_paths="/path/to/Solution.zip",
    project="gulf",
    name="case_2035",
)

datasets = scenario.list_datasets()
category_maps = scenario.list_category_maps()
generation_by_area = scenario.query("generation", group_by=["gen_area"])
generation_by_area.to_csv("/approved/output/generation_by_area.csv", index=False)
```

`Scenario.from_plexos_duckdb` accepts one `str`/`Path` or a list of ZIP/DuckDB paths. ZIP inputs are converted to a sibling `.duckdb` cache only when that cache is missing or older than the ZIP. Use `force_convert=True` only with user approval.

Do not use `from gat import Scenario`: the installed package root exports no symbols. Import `Scenario` from `gat.scenario`.

## Verified Public API Map

### Scenario construction and lifecycle

| Import | Public API | Purpose |
|---|---|---|
| `gat.scenario` | `Scenario.from_plexos_duckdb(solution_paths, project="plexos", name="duckdb", force_convert=False, db=None, full_ingest=False)` | Build and ingest a ZIP/DuckDB-backed scenario. Leave `full_ingest=False` unless the analysis needs a report table outside default compositions. |
| `gat.scenario` | `Scenario.ingest(dataset_filter=None, include_system=True)` | Ingest a manually constructed scenario. Normal ZIP scripts do not need it after `from_plexos_duckdb`. |
| `gat.scenario` | `scenario.schema` | Read the DuckDB schema name. |

### Discovery, retrieval, and query

| Public API | Purpose |
|---|---|
| `scenario.list_datasets()` | Return `DatasetInfo` objects describing raw and composed system/simulation datasets. Inspect before querying. |
| `scenario.get_dataset(name)` | Return a raw system/simulation or composed dataset as a DataFrame. |
| `scenario.list_category_maps(dataset=None)` | List category maps; ZIP PLEXOS normally registers `gen_area` from Region-to-Generator memberships. |
| `scenario.query(dataset, group_by=None, palette=None)` | Return a wide DataFrame. Grouped output has category rows and timestamp columns. `group_by` and `palette` are mutually exclusive. |
| `scenario.sql(query)` | Read-only SQL escape hatch when no public analytic/query method can express the request. |

### Default PLEXOS composed datasets

| Dataset | Source report view |
|---|---|
| `generation` | `ST__Interval__Generators__Generation` |
| `availability` | `ST__Interval__Generators__Available_Capacity` |
| `load` | `ST__Interval__Regions__Load` |
| `unserved` | `ST__Interval__Regions__Unserved_Energy` |
| `line_flow` | `ST__Interval__Lines__Flow` |
| `storage_charging` | `ST__Interval__Storages__Pump_Load` |
| `production_cost` | `ST__Interval__Generators__Total_Generation_Cost` |

The result-specific raw report tables appear in `list_datasets()`. Do not assume an optional PLEXOS report is present. `Storage` generation is intentionally not included in `generation`, preventing duplicate Generator/Storage accounting.

### Built-in analytics

| Public API | Purpose |
|---|---|
| `scenario.net_load(load_dataset="load", generation_dataset="generation", vre_categories=None, area_map="native_area", tech_map=None)` | Calculate area load minus VRE generation. Supply valid registered maps when filtering VRE. |
| `scenario.curtailment(generation_dataset="generation", availability_dataset="availability", vre_categories=None, tech_map=None)` | Calculate `max(availability - generation, 0)`. |
| `scenario.ramp_rate(dataset="generation", group_by=None)` | Calculate MW/min between timestamp columns. |
| `scenario.line_loading(flow_dataset="line_flow", rating_map=None)` | Calculate absolute line flow as a percentage of rating. |
| `scenario.line_utilization(thresholds=None, flow_dataset="line_flow", rating_map=None)` | Return 0/1 utilization flags for loading thresholds. |

### Categories, palettes, and advanced composition

| Import/API | Purpose |
|---|---|
| `from gat.categories import CategoryMap` | Define a user category map from a mapping dictionary or file. |
| `scenario.add_category_map(category_map)` | Register a `CategoryMap` with the scenario. |
| `from gat.models.palette import Palette, DisplayCategory, CategoryMapping, GeneratorOverride, VREClassification, LoadClassification` | Define display grouping, colors, stack order, overrides, and VRE/load classifications. |
| `scenario.register_palette(palette)` / `scenario.list_palettes()` | Register and inspect palettes. |
| `scenario.query(dataset, palette=palette_or_name)` | Aggregate and order a result using a registered palette. |
| `from gat.datasets import DatasetComposition` then `scenario.add_composition(...)` / `scenario.edit_composition(...)` | Add or adjust a composition only when a needed raw report view exists and default coverage is insufficient. |

### Lower-level public components

Use only when `Scenario.from_plexos_duckdb` cannot meet a documented requirement.

| Import | Public API | Purpose |
|---|---|---|
| `gat.datahelpers.plexos_duckdb` | `PlexosDuckDBSource(solution_paths, force_convert=False)` | Discover report tables, objects, memberships, pivot a report view, or issue parameterized queries. Supports `with`. |
| `PlexosDuckDBSource` | `report_tables()`, `objects(class_name)`, `membership_map(parent_class, child_class)`, `pivot_wide(table, property_col)`, `query(sql, parameters=None)`, `close()` | Inspect a converted solution without hand-parsing ZIP contents. |
| `gat.systems.plexos_duckdb` | `PlexosDuckDBSystem(solution_paths, classes=None, force_convert=False)` | Provide public PLEXOS system datasets and generator/branch ratings. |
| `gat.simulations.plexos_duckdb` | `PlexosDuckDBSimulation(solution_paths, compositions=None, force_convert=False)` | Provide raw report tables and configurable composed simulation datasets. |
| `gat.backends.duckdb_backend` | `GATDatabase(path=None)` | Supply an optional database when manual scenario construction is necessary. |

## CSV Export

- Export the DataFrame produced by the selected public scenario method with `DataFrame.to_csv(output_path, index=False)`.
- Confirm whether the requested output is GAT's native wide shape or a tidy shape before pivoting/melting.
- Validate the file exists, is nonempty, and has the requested columns. For large data, report row and column counts instead of printing the whole table.

## Plotting

There is no verified ZIP-backend `Scenario.plot` method in GAT 0.1.1. The public plotting surface is `gat.quickplots`, which imports `matplotlib` and contains stateless functions such as:

- Dispatch: `plot_dispatch_stack_bar`, `plot_stacked_area_window`, `plot_dispatch_window`, `plot_annual_system_dispatch_stack`, `plot_monthly_system_dispatch_stack`, `plot_mean_hourly_dispatch`, and area/curtailment counterparts.
- Transmission: `plot_loading_ranked`, `plot_lines_utilization`, `plot_flow`, `plot_hourly_boxplot`, and `plot_hourly_box_monthly`.
- Core: `plot_stacked_component_area`, `plot_stacked_component_bar`, `plot_component_donut`, `plot_series_heatmap`, and `plot_series_sorted`.
- Backend registry: `gat.quickplots.backends.get_backend`, `set_default_backend`, `list_backends`, and `register_backend`.

Before selecting one, inspect its public signature with `inspect.signature` and prepare the documented DataFrame orientation. ZIP `scenario.query(...)` returns category rows by timestamp columns; many legacy dispatch helpers expect a timestamp index and technology columns, so use explicit pandas transpose/index conversion and verify the resulting shape. This is data shaping, not a substitute for GAT aggregation.

After rendering, use the figure object returned by the selected public function or its public backend to save an explicitly approved image path. Verify that the file exists and has nonzero size. Do not import `gat.quickplots` until the Matplotlib preflight succeeds.

## Forbidden Legacy And Private APIs

- No `gat.scenariohandlers.PlexosScenario`, `gat.datahelpers.h5Parsers`, `.h5`-only parsers, H5 metadata groups, or `scenario.plot` for ZIP-backed analysis.
- No `_`-prefixed modules, attributes, methods, cache manipulation, or direct DuckDB connections hidden behind GAT objects.
- No raw `h5py`, ZIP XML scraping, or manual report parsing when the public ZIP backend can retrieve the data.
- No unverified package-root imports. Validate an import against this skill or the installed package before use.

## Validation Checklist

1. Run the preflight and report missing optional dependencies.
2. Confirm `scenario.list_datasets()` contains every requested dataset.
3. Confirm selected category maps exist before grouping.
4. Validate CSV output schema or image output existence/nonzero size.
5. Report any missing PLEXOS report tables, unmapped entities, converter cache creation, or current backend limitation.