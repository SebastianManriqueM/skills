---
name: powersystems-jl
description: 'Work with PowerSystems.jl (PSY) and PSY.System: construct, import, inspect, validate, edit, and serialize cases; query components, buses, AC/DC branches, generators, loads, storage, and areas; handle units, topology, subsystems, forecasts/time series, costs and market bids, reserve services, outages, supplemental attributes, plant/hydro associations, and dynamic models. Use for get_components, get_component, get_bus/get_arc, get_rating, get_base_power, with_units_base, add_component!, and related APIs. Verified against stable v5.12.5; check the project pin.'
user-invocable: true
---

# PowerSystems.jl Working Reference

## When to use

Use this skill when a Julia task reads or changes a `PSY.System`: topology,
device data, schedules, costs, operating requirements, or dynamics. PSY owns the
data model, not the solve: use PowerFlows for power flow, PowerNetworkMatrices
for network matrices and reductions, PowerSimulations for operations models and
saved results, and PowerSimulationsDynamics for dynamic simulations. Confirm
that the intended consumer supports the component and formulation.

## Version and release guardrails

- Check `Base.pkgversion(PSY)` and the active `Manifest.toml` (including
  InfrastructureSystems for storage, time-series, and units APIs). Reuse the
  producer's environment when opening serialized data; don't update pins just
  to inspect a case. Tagged v5.12.5 declares Julia 1.10+ and
  InfrastructureSystems 3.6+ within major version 3.
- The [v5.12.4 to v5.12.5 tag diff](https://github.com/Sienna-Platform/PowerSystems.jl/compare/v5.12.4...v5.12.5)
  fixes `MarketBidCost` construction when **both** no-load and shutdown costs
  are integers, including on deserialization. It normalizes both to `Float64`.
  Independently, a scalar startup cost goes into `hot`, with `warm` and `cold`
  set to zero; use explicit stages for multi-start bids.
- The [release notes](https://github.com/Sienna-Platform/PowerSystems.jl/releases/tag/v5.12.5)
  list changes not in the tagged tree. Do not assume v5.12.5 has
  `SeriesCompensator`, the new currency/rebasing API, reader `lazy` forwarding,
  kA migration, or `Area` scheduled interchange/off-area load fields. Those
  entries concern development work; check the actual installed methods and
  field units before porting code.

## Open, build, edit, and save a system

| Task | Pattern |
|---|---|
| Open an existing case | `PSY.System(path)` for serialized PSY JSON, MATPOWER `.m`, or PSS/e `.raw`. Use `PSY.System(raw_path, dyr_path)` to load matching dynamic records. |
| Build from input tables or fixtures | Use `PSY.PowerSystemTableData` and the tagged input guides for tabular data, or `PowerSystemCaseBuilder` in the project environment for known cases. Don't treat case-builder APIs as part of PSY. |
| Construct or edit | Start with `PSY.System(base_mva)`; add areas/zones before referencing buses, buses before branches/injections, and devices before service, dynamic, and time-series associations. Use `add_component!`, `remove_component!`, and typed setters instead of mutating fields or collections. |
| Rename or renumber | Use `PSY.set_name!(sys, component, name)` for an attached component and `PSY.set_bus_number!(sys, bus, number)` for an attached bus. Verify downstream references and external mappings keyed by the old identifiers. |
| Validate and save | Run `PSY.check(sys)` and `PSY.check_components(sys)` after edits, or serialize with `PSY.to_json(sys, output_path; runchecks = true)`. Keep the JSON and its emitted metadata/validation/time-series sidecars together. Reopen with `PSY.System(output_path)` and verify the edited data and associations. |

Don't disable `runchecks` to make an invalid case pass. If diagnosing an import
with checks off, document why and validate before using or delivering the case.
Record import options and compare component counts, reference bus, units, and key
ratings against the source: parsers can normalize bus types, transformer data,
and component classifications. `from_json` from text is not a substitute for
loading a saved bundle with its time series.

## Component lookup and identity

```julia
import PowerSystems as PSY

sys = PSY.System(case_path)
bus = PSY.get_component(PSY.ACBus, sys, bus_name)
isnothing(bus) && error("AC bus $bus_name is not in this system")
gens_at_bus = collect(PSY.get_available_components(PSY.Generator, sys) do gen
    PSY.get_bus(gen) === bus
end)
```

- `get_components(T, sys)` includes unavailable components; use
  `get_available_components` when the task actually requires availability.
  `get_available` is a data flag, not proof of dispatch, commitment, or realized
  availability after schedules and outages. Both list APIs return iterators;
  collect for indexing or before mutating the collection. Filter with a `do`
  block or `get_components(predicate, T, sys)`, not a `filter_func` keyword.
- `get_component(T, sys, name)` returns `nothing` for a missing name and can
  throw for an ambiguous abstract-type lookup. Use a known concrete type or
  `get_components_by_name(AbstractType, sys, name)` and resolve all matches.
  For stored identities use `get_component(sys, uuid)` within the same
  identity lineage; independently built or re-ID'd systems can have new UUIDs.
- `PSY.get_bus(sys, name_or_number)` searches **AC buses**. Use
  `get_component(PSY.DCBus, sys, name)` for DC. Same-system object identity
  (`===`) works for attachments; between cases use documented IDs or a verified
  mapping. Neither a name nor a bus number is a positional index.
- For reusable or grouped selection, see `make_selector`, `get_components`,
  and `get_groups`. Use `get_existing_component_types(sys)` or `show_components`
  to discover what a particular case actually contains.

## Units: getters, setters, and constructors

`PSY.get_units_base(sys)` reports the active convention for unit-aware fields.
`SYSTEM_BASE` is the default (system-base per unit), `DEVICE_BASE` uses each
device's own base, and `NATURAL_UNITS` gives natural units for supported fields.
Do not treat every numeric getter as per unit: `get_base_power` is MVA,
`get_base_voltage` is kV, and AC voltage angles are stored in radians.

```julia
rating_mva = PSY.with_units_base(sys, PSY.UnitSystem.NATURAL_UNITS) do
    PSY.get_rating(line)
end
```

- Use `with_units_base` for scoped reads/edits of attached components; it
  restores the prior setting. Don't multiply a natural-unit value by system
  base again. Use `set_units_base_system!` only when intentionally changing
  the convention for subsequent code.
- Constructors do not interpret unattached inputs in a system's current units.
  Check type-specific bases (device-base power generally; lines can use the
  intended system base when no device base is supplied). Pass explicit units
  where an API accepts them, such as for cost curves. Use unit-aware setters
  for natural-unit data on attached components.
- Changing the display/access basis is not rebasing stored equipment data.
  Verify physical invariants when changing a component base, especially for
  transformer impedance, limits, and cost-curve breakpoints. Consult the tagged
  unit and transformer guides instead of applying an MVA factor to every field.

## Buses, branches, and aggregation

| Select | Meaning and typical access |
|---|---|
| `PSY.Bus`, `PSY.ACBus`, `PSY.DCBus` | Choose the appropriate family. For AC use `get_number`, `get_base_voltage`, `get_bustype`, `get_area`, `get_load_zone`; area or zone may be unset. |
| `PSY.ACTransmission <: PSY.ACBranch` | AC transmission lines (`Line`, `MonitoredLine`), transformers, and other transmission types. Not all are two-terminal. Check the `ThreeWindingTransformer` star-bus model before processing transformer endpoints. |
| `PSY.TwoTerminalHVDC <: PSY.ACBranch` | HVDC links between AC buses, e.g. `TwoTerminalGenericHVDCLine`, `TwoTerminalVSCLine`, `TwoTerminalLCCLine`. Check directional limits and converter data, not just a scalar rating. |
| `PSY.DCBranch <: PSY.Branch` | Branches connecting DC nodes, e.g. `TModelHVDCLine`. This is not the supertype for all HVDC links. |
| `PSY.AreaInterchange <: PSY.Branch` | Area-level interchange representation, not a physical AC line. `Branch` is too broad for AC power-flow graph queries. |

For a two-terminal AC line, `PSY.get_arc(line)` and
`PSY.get_from(arc)`/`PSY.get_to(arc)` give the directed endpoints.
`get_rating`, `get_rating_b`, and `get_rating_c` are available on supported
types. Choose normal vs emergency ratings according to the study and handle
missing/invalid ratings explicitly. An apparent-power rating (MVA) is not
automatically an active-power limit (MW). Impedance and shunt getters depend on
the type; for example, `Line` has a from/to `get_b` tuple. A stored
`get_active_power_flow` value is not a realized simulation series.

For physical parallel-circuit discovery in one system, match **unordered** bus
pairs, preserve each branch's **ordered** arc, and use that orientation for
signed flows. Don't assume every device sharing endpoints is electrically
interchangeable. For model reductions, use the consumer's reduction mapping
rather than reconstructing it from endpoint names.

Use `PSY.get_buses(sys, area_or_zone)` for AC buses or
`get_components_in_aggregation_topology(T, sys, area_or_zone)` for
`StaticInjection` types. `get_aggregation_topology_mapping` is useful when AC
buses have their area/zone assigned; check for unset relationships first.
For named study subsets use `add_subsystem!`,
`add_component_to_subsystem!`, and `get_components(T, sys; subsystem_name = ...)`.
`from_subsystem` creates a standalone system, so include dependent buses,
topology, and required references before exporting.

## Injections, hydro, and plant models

| Family | Start here |
|---|---|
| Generation | `Generator`, or `ThermalGen`, `RenewableGen`, `HydroGen`. Read `get_bus`, `get_active_power`, `get_reactive_power`, or `get_max_active_power` as applicable. Inspect the concrete method before assuming `get_active_power_limits`, `get_reactive_power_limits`, `get_prime_mover_type`, or `get_fuel` exist on every generator. |
| Load and reactive devices | `ElectricLoad` and `StaticLoad`; distinguish `PowerLoad`, `StandardLoad` (ZIP), controllable/interruptible/shiftable loads, and shunts. Don't interpret a ZIP load as a single constant-power field or ignore its conforming/nonconforming designation. |
| Storage and hybrid | `Storage` / `EnergyReservoirStorage`; inspect power limits, energy capacity/state, efficiency, and initial conditions separately. For `HybridSystem` use the subcomponent accessors and avoid counting the parent and its subcomponents twice. |
| Hydro | Use `HydroDispatch` for the appropriate dispatch-only model; reservoir models use `HydroTurbine` or `HydroPumpTurbine` plus separate `HydroReservoir` objects. Link with `set_upstream_turbine!` / `set_downstream_turbine!` and verify head/tail mappings. `HydroEnergyReservoir` and `HydroPumpedStorage` are not PSY v5 types. |
| Plant groupings | Use the typed `ThermalPowerPlant`, `HydroPowerPlant`, and `RenewablePowerPlant` attributes and shaft/penstock/PCC association APIs. Inspect combined-cycle configuration and exclusion groups; don't infer relationships from names or count groupings as additional generation. |

`StaticInjection` covers more than generators. Start with the narrowest
abstract family matching the task, then use concrete types when a field or
consumer capability is type-specific.

## Time series, forecasts, and batch I/O

| Need | Pattern |
|---|---|
| Discover before reading | `get_time_series_keys(owner)`; inspect type, name, resolution, and other stored metadata. The owner might be a device, service, or supplemental attribute. |
| Add data | Build `SingleTimeSeries` from a `TimeSeries.TimeArray`, or a forecast such as `Deterministic`, `Probabilistic`, or `Scenarios` when the consumer expects windows. Use `add_time_series!` on the correct owner; use cost-specific setters for fuel or bid series. |
| Read data | `get_time_series` retrieves a series object; `get_time_series_array`, `get_time_series_timestamps`, and `get_time_series_values` extract data. Specify `start_time` for the intended forecast window and `len` for the number of steps. |
| Build rolling windows from a profile | Use `transform_single_time_series!` with an explicit horizon and interval. Confirm available windows, forecast initial times, resolution, and coverage with `check_time_series_consistency` for the intended type. |
| Reduce repeated I/O | Use `begin_time_series_update` for a batch of writes and documented `open_time_series_store!`, `StaticTimeSeriesCache`, or `ForecastCache` for recurring reads. Match reader keywords to the installed InfrastructureSystems API. |

Forecast timestamps, resolution, horizon, and interval are different concepts.
Validate coverage for every required owner, including the final lookahead.
Do not confuse normalized fractions with MW or apply a registered
`scaling_factor_multiplier` twice; inspect `ignore_scaling_factors` when
comparing physical values to raw samples. Keep one scenario's axes separate
from the expected chronological series.

## Costs, services, and supplemental attributes

- **Costs and bids:** inspect `get_operation_cost`, `get_variable_cost`, and
  the curve data and `get_power_units`. Distinguish an input-output curve
  from an incremental or average-rate curve; fuel price times heat rate is
  not already a monetary curve. Use `CostCurve` or `FuelCurve` as appropriate.
  For `MarketBidCost` use `make_market_bid_curve` or the supported incremental,
  decremental, import/export, and service offer setters. For time-varying
  offers or fuel prices, use the setters taking `sys` so the series is attached
  and referenced correctly. Check startup/no-load/shutdown costs separately.
- **Services:** attach a reserve, AGC, or transmission-interface service with
  `add_service!(sys, service, contributors)` as appropriate. Inspect
  `get_services(device)` and `get_contributing_devices(sys, service)`;
  service definition, membership, direction, requirement, and bid are
  distinct. Preserve a `TransmissionInterface` direction mapping when
  replacing branches.
- **Attributes:** use `add_supplemental_attribute!(sys, component, attribute)`
  and `get_supplemental_attributes(T, sys_or_component)` for typed metadata
  such as geography, emissions, plant groupings, and outages. Use
  `get_component_supplemental_attribute_pairs` when you need the owners along
  with each attribute. Prefer supported attributes over `ext` for modeled
  relationships; use `begin_supplemental_attributes_update` for bulk writes.
- **Outage and contingency data:** distinguish `FixedForcedOutage`,
  `GeometricDistributionForcedOutage`, and `PlannedOutage`. The component
  carrying an outage is not the list of monitored components. Attach a
  planned schedule to the outage attribute itself; verify its time grid.
  A PSY attribute is a data definition, not proof the downstream model used it.

## Dynamic models

Use the static network and injections as the base layer. Attach a
`DynamicGenerator` or `DynamicInverter` to its static injection with
`add_component!(sys, dyn_injector, static_injector)`. Inspect
`get_dynamic_injector` and the constituent models (e.g. machine, shaft, AVR,
governor, PSS, converter, controls, PLL/filter). Use independent model objects
for distinct devices and check device-base parameters, model support, and
initial-state consistency. For `DynamicBranch` and RAW/DYR imports, verify
the static-to-dynamic associations and unmatched records before initializing
the dynamics consumer.

## Common pitfalls

| Avoid | Do instead |
|---|---|
| Multiplying every power or rating getter by system MVA | Check the active basis, field units, and component base; use a scoped natural-units read. |
| Iterating only `Line`, or treating all `ACBranch` as passive two-end AC lines | Select by physical purpose and test each family's endpoint, rating, and orientation rules. |
| Assuming an abstract-type name is unique, or comparing references from separately loaded cases | Resolve a concrete type or inspect all matches; reconcile stable identities across cases. |
| Treating availability, forecasts, or stored power setpoints as solved dispatch | Read the matching solver/consumer output for the run, time, and problem of interest. |
| Editing `.internal`, topology, service, or association fields directly | Use system-aware APIs, validate dependencies, and check the serialized round trip. |
| Copying only the system JSON or treating an export with checks disabled as valid | Keep the full bundle, reopen in the compatible environment, and verify attachments and data coverage. |
| Copying a release-note or development-doc API into a stable environment | Check the tag diff and the installed method, particularly across v5/psy6. |

## Where to go deeper

- [Stable documentation](https://sienna-platform.github.io/PowerSystems.jl/stable/) and
  [tagged public API, type tree, and model references](https://github.com/Sienna-Platform/PowerSystems.jl/tree/v5.12.5/docs/src/reference).
- [Tagged how-to guides](https://github.com/Sienna-Platform/PowerSystems.jl/tree/v5.12.5/docs/src/how_to):
  parsing, serialization, unit bases, v4-to-v5 migration, subsystems, bids,
  outages, and data extensions. For new package types, follow `add_new_types.md`
  and the generator/descriptors workflow rather than editing generated structs.
- [Tagged explanations](https://github.com/Sienna-Platform/PowerSystems.jl/tree/v5.12.5/docs/src/explanation)
  and [runnable upstream tutorials](https://github.com/Sienna-Platform/PowerSystems.jl/tree/v5.12.5/docs/src/tutorials)
  cover case construction, data manipulation, time series, and dynamics.
