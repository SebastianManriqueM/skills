---
name: plexosdb_api
description: "Use when: writing, reviewing, debugging, or documenting Python that uses plexosdb to manage PLEXOS XML or SQLite databases; calling PlexosDB, SQLiteManager, XMLHandler, ClassEnum, CollectionEnum, PropertyRecord, or the documented plexosdb.enums.Schema API. Use only public APIs."
---

# PlexosDB Public API Reference

This reference is verified against the installed `plexosdb` 1.5.0 package. Prefer package-root imports:

```python
from plexosdb import (
    ClassEnum,
    CollectionEnum,
    PlexosDB,
    PropertyRecord,
    SQLiteManager,
    XMLHandler,
)
```

## Public-API Boundary

`plexosdb.__all__` contains exactly the six names above. Use package-root symbols whenever they express the task. A documented, non-private symbol needed by a public method may be imported from its module; for example, `Schema` from `plexosdb.enums` is required by `XMLHandler.iter()` and `XMLHandler.get_records()`. Do not use underscore-prefixed symbols, private attributes such as `database._db`, undocumented internals, or private modules.

## Choose the Right Interface

| Need | Public interface |
|---|---|
| Read or mutate PLEXOS objects, memberships, properties, scenarios, categories, attributes, or metadata | `PlexosDB` |
| Import a PLEXOS XML into SQLite or export SQLite to PLEXOS XML | `PlexosDB.from_xml()` / `PlexosDB.to_xml()` |
| Create a new PLEXOS schema | `PlexosDB(new_db=True)` then `create_schema()` |
| Execute a generic SQLite operation not represented by `PlexosDB` | `SQLiteManager` with bound parameters |
| Parse, build, or write XML elements directly | `XMLHandler` |
| Supply required PLEXOS object/relationship identifiers | `ClassEnum` and `CollectionEnum` |
| Select a PLEXOS XML table with `XMLHandler` | `plexosdb.enums.Schema` |
| Type a returned property mapping | `PropertyRecord` |

Prefer `PlexosDB`; `SQLiteManager` is lower-level and can bypass model invariants.

## `ClassEnum` and `CollectionEnum`

Use enum members instead of strings for PLEXOS object classes and relationships. Important `ClassEnum` members include `System`, `Generator`, `Fuel`, `Battery`, `Storage`, `Emission`, `Reserve`, `Region`, `Zone`, `Node`, `Line`, `Transformer`, `Interface`, `DataFile`, `Timeslice`, `Scenario`, `Model`, `Horizon`, `Report`, `Constraint`, `Variable`, and `Purchaser`.

`CollectionEnum` identifies parent-child relationships, including `Generators`, `Fuels`, `Nodes`, `Storages`, `Batteries`, `Emissions`, `Reserves`, `Regions`, `Zones`, `Lines`, `Transformers`, `Interfaces`, `Models`, `Scenarios`, `Horizons`, `Reports`, `DataFiles`, `Constraints`, `Variables`, and `Purchasers`. Use only a collection valid for the specified parent and child classes; verify it with `PlexosDB.list_collections()` or the existing model before a mutation.

```python
from plexosdb import ClassEnum, CollectionEnum

generator_class = ClassEnum.Generator
generator_collection = CollectionEnum.Generators
```

## `PlexosDB`

`PlexosDB(fpath_or_conn=None, new_db=False, **kwargs)` is the high-level PLEXOS database API. Pass an XML/SQLite path, an existing `sqlite3.Connection`, or `None` for an in-memory database. Use `new_db=True` only when intentionally creating an empty database; create its schema before adding data.

### Lifecycle and Exchange

| Method | Use when |
|---|---|
| `PlexosDB.from_xml(xml_path, schema=None, **kwargs)` | Import an existing PLEXOS XML into a new SQLite-backed instance. |
| `create_schema(schema=None, *, seed_defaults=False, version="9.2")` | Initialize a deliberately new database schema. |
| `to_xml(target_path)` | Write the database as PLEXOS XML to a new target. |
| `import_from_csv(source_path, *, tables=None)` | Load CSV tables into a database. |
| `to_csv(target_path, *, tables=None)` | Export all or selected database tables to CSV. |
| `backup_database(target_path)` | Create a backup before an authorized destructive database change. |
| `version` / `get_plexos_version()` | Read the loaded model's PLEXOS version before version-sensitive work. |
| `validate_database(*, fix_issues=False)` | Check integrity after structural changes; review results before accepting fixes. |

### Object, Category, and Membership Operations

| Method | Use when |
|---|---|
| `add_object(class_enum, /, *, name, category=None, description=None)` | Create one typed PLEXOS object. |
| `add_objects(objects)` | Create a validated batch of object records. |
| `add_custom_column(...)` / `get_custom_columns(class_enum=None)` | Create or inspect custom schema columns when the PLEXOS model contract explicitly requires them. |
| `get_object_id(class_enum, /, name, *, category=None)` | Resolve one object ID. |
| `get_objects_id(*object_names, class_enum)` / `list_objects_by_class(class_enum, *, category=None)` | Resolve or list objects in a class. |
| `update_object(class_enum, object_name, *, new_name, new_category=None, new_description=None)` | Rename or change object metadata. |
| `delete_object(class_enum, /, *, name)` | Remove an object and memberships only when explicitly authorized. |
| `copy_object(object_class, original_object_name, new_object_name, copy_properties=True, copy_attributes=True)` | Clone an object plus related records. |
| `add_category(class_name, category, *, rank=None)` / `list_categories(class_enum)` | Manage class categories. |
| `update_category(category, new_name, *, class_name)` / `delete_category(category, *, class_name)` | Rename or remove a category. |
| `add_membership(parent_object_name, child_object_name, /, *, parent_class, child_class, collection)` | Create a typed relationship. |
| `delete_membership(...)` / `get_membership_id(...)` | Remove or resolve one relationship. |
| `list_object_memberships(...)`, `get_memberships_system(...)` | Read a model's memberships. |
| `list_child_objects(...)` / `list_parent_objects(...)` | Traverse an object graph. |
| `copy_object_memberships(object_class, original_name, new_name)` | Copy relationships after object cloning. |
| `add_memberships_from_records(records)` | Add validated membership records in bulk. |
| `check_class_exists(...)`, `check_collection_exists(...)`, `check_category_exists(...)`, `check_object_exists(...)`, `check_membership_exists(...)` | Verify the corresponding schema entity before creating or reusing it. |

### Property Operations

Use property methods for PLEXOS values rather than SQL. Identify the object class, object name, property, collection, parent class, scenario, band, and date range where applicable. Use `list_valid_properties()` before setting an unfamiliar property.

| Method | Use when |
|---|---|
| `add_property(...)` | Add one property record with its optional scenario, band, date, text, datafile, timeslice, or variable context. |
| `add_properties_from_records(records)` | Add a validated batch of property records. |
| `add_band(...)` | Add a property band when the requested property representation requires one. |
| `update_property(object_name, property_name, new_value, /, *, object_class, scenario=None, band=None, collection=None, parent_class=None)` | Change one existing property value. |
| `update_properties(updates)` | Apply validated property changes in a single transaction. |
| `delete_property(...)` | Remove a specific property record. |
| `get_object_properties(class_enum, /, name, property_names=None, *, parent_class_enum=None, collection_enum=None, category=None, scenario=None, scenario_category=None)` | Read a selected object's properties as `PropertyRecord` mappings. |
| `iterate_properties(*, class_enum=None, object_names=None, property_names=None, parent_class=None, collection=None, category=None, scenario=None, scenario_category=None, batch_size=1000)` | Stream large property result sets without loading all rows. |
| `has_properties(class_enum, /, name, *, collection_enum=None, category=None)` | Check whether an object has properties. |
| `get_object_data_ids(...)` | Resolve property record IDs for date/text/metadata updates. |
| `get_property_id(...)` / `get_property_unit(...)` | Inspect a property's schema identity and unit. |
| `list_valid_properties(collection_enum, /, parent_class_enum, child_class_enum)` | Discover valid properties for a relationship. |
| `list_valid_properties_report(...)` | Discover report-specific valid properties. |
| `set_date_range(data_id, /, *, date_from=None, date_to=None)` | Set a property's active date range. |
| `check_property_exists(...)` / `check_data_id_exist(data_id)` | Check a property definition or data record before dependent work. |

### Scenario, Attribute, Text, and Metadata Operations

| Method | Use when |
|---|---|
| `add_scenario(name, *, category=None, description=None)` / `list_scenarios()` | Create or list scenarios. |
| `get_scenario_id(name)` / `check_scenario_exists(name)` | Resolve or test scenario identity. |
| `update_scenario(scenario_name, *, new_name=None, new_category=None, new_description=None)` | Change scenario metadata. |
| `create_object_scenario(object_name, scenario_name, properties, /, *, object_class, description=None, collection=None, parent_class=None, base_scenario=None)` | Create an object scenario with a complete property set. |
| `list_scenarios_by_model(model_name)` | Read model-associated scenarios. |
| `add_attribute(...)`, `add_attributes_from_records(records)`, `get_attribute(...)`, `get_attributes(...)`, `update_attribute(...)`, `delete_attribute(...)`, `list_attributes(...)` | Manage one or many object attributes. |
| `check_attribute_exists(...)` | Check an attribute definition before creating or assigning it. |
| `add_text(data_id, text_value, /, *, class_id)` / `get_text(...)` / `update_text(...)` / `delete_text(...)` | Manage text attached to property data. |
| `add_metadata(...)`, `get_metadata(...)`, `delete_metadata(...)` | Manage object, membership, or data metadata. |
| `check_tag_exists(data_id, object_id)` | Check a property-data tag before adding duplicate associations. |
| `add_datafile_tag(...)`, `add_time_slice(...)`, `add_variable_tag(...)` | Attach a property data record to a data file, timeslice, or variable. |
| `add_report(...)` | Create a report definition. |

### Inspection and Configuration

Use these before writing unknown model values: `list_classes()`, `list_collections(...)`, `list_models()`, `list_reports()`, `list_units()`, `get_unit(unit_id)`, `get_class_id(class_enum)`, `get_collection_id(collection, /, parent_class_enum, child_class_enum)`, `get_category_id(class_enum, /, name)`, `get_category_max_id(class_enum)`, `get_attribute_id(class_enum, /, name)`, `get_config(element=None)`, `set_config(element, value)`, `get_custom_columns(class_enum=None)`, and `query(query_string, params=None)`.

`query()` is read-only. Always bind values through `params`; do not interpolate external values into SQL.

### Minimal Safe Pattern

```python
from pathlib import Path

from plexosdb import ClassEnum, PlexosDB

source = Path("input.xml")
target = Path("output.xml")
database = PlexosDB.from_xml(source)

records = database.get_object_properties(
    ClassEnum.Generator,
    "Generator A",
    property_names="Max Capacity",
)
assert records

database.update_property(
    "Generator A",
    "Max Capacity",
    250.0,
    object_class=ClassEnum.Generator,
)
issues = database.validate_database()
assert not any(issues.values())
database.to_xml(target)
```

## `PropertyRecord`

`PropertyRecord` is a `TypedDict` returned by `get_object_properties()` and `iterate_properties()`. Treat its keys as optional. Common keys are `name`, `category`, `parent_class`, `child_class`, `property`, `value`, `unit`, `band`, `date_from`, `date_to`, `scenario_name`, `timeslice_id`, `datafile_name`, `variable_name`, `text`, and `action`.

```python
from plexosdb import PropertyRecord

def capacity_value(record: PropertyRecord) -> float | None:
    value = record.get("value")
    return value if isinstance(value, float) else None
```

## `SQLiteManager`

`SQLiteManager(fpath_or_conn=None, *, config=None, initialize=True)` is an exported generic SQLite wrapper. Use it only when the high-level API has no suitable method. It accepts a path, connection, or in-memory database and exposes `connection`, `config`, `sqlite_version`, and `tables` properties.

| Methods | Use when |
|---|---|
| `query()`, `fetchone()`, `fetchall()`, `fetchone_dict()`, `fetchall_dict()` | Execute parameterized read queries. |
| `iter_query()` / `iter_dicts()` | Stream large query results. |
| `execute()`, `executemany()`, `executescript()` | Execute controlled SQL changes. |
| `transaction()` | Group related generic SQLite writes atomically. |
| `insert_records(table_name, records)` | Insert trusted records represented by dictionaries. |
| `backup(target_path)` / `close()` / `optimize()` | Maintain an SQLite file. |
| `list_table_names()` / `last_insert_rowid()` / `add_collation()` | Inspect or support low-level database work. |

Use placeholders for all external values:

```python
from plexosdb import SQLiteManager

manager = SQLiteManager("model.sqlite")
rows = manager.fetchall_dict(
    "SELECT name FROM t_object WHERE name = ?",
    ("Generator A",),
)
```

## `XMLHandler`

`XMLHandler(fpath=None, namespace="http://tempuri.org/MasterDataSet.xsd", in_memory=True, initialize=False)` is a direct XML utility. Use `XMLHandler.parse(fpath)` to parse XML, `XMLHandler(initialize=True)` to create an empty document, `create_table_element(rows, column_types, table_name)` to add table records, and `to_xml(fpath)` to write the document.

`iter()` and `get_records()` accept the documented public `Schema` enum. Prefer `PlexosDB.from_xml()` and `PlexosDB` query methods for normal model data; use direct XML reading when the task specifically requires XML table access.

```python
from plexosdb import XMLHandler
from plexosdb.enums import Schema

xml = XMLHandler.parse("model.xml")
object_rows = xml.get_records(Schema.Objects)
```

## Validation Rules

1. Prefer imports from `plexosdb`; use a documented, non-private submodule symbol only when a public API requires it.
2. Use `ClassEnum` and `CollectionEnum`, never raw names where an enum is accepted.
3. Read existing object/property/schema state before a mutation.
4. Use a separate output path or `SQLiteManager.backup()` before destructive work.
5. Test with an isolated fixture, then call `validate_database()` after structural PLEXOS changes.