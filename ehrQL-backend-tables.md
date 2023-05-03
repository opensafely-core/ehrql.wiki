The tables that are available for use in ehrQL
depend on which data backend that you will access.

We can consider two kinds of table:

* core tables
* backend-specific tables

## Core tables

The examples in this documentation so far have been querying the _core_ tables.

The core tables are intended to be compatible with multiple different backends.
If you *only* use the core tables,
then your ehrQL dataset definition will be compatible with different data backends,
without having to make any changes.

### Importing core tables

Make the core tables available for use in a dataset definition
with import statements like:

```python
from ehrql.tables.beta.core import medications, patients
```

where the `ehrql.tables.beta.core` specifies that we are using the core tables.

:spiral_notepad: Read the page on the [ehrQL data schema](The-ehrQL-data-schema)
to learn how to understand which core tables are available,
and the data schema for those tables.

## Backend-specific tables

Different data backends may opt to provide additional data tables other than the core tables.
You may wish to access these tables if the core tables are not sufficient
to answer the research question of interest.

:warning: When using backend-specific tables in a dataset definition,
your dataset definition will be only compatible with that backend.

:construction: TPP is the most fully developed backend,
offering several data tables.
Implementation of other backends is still in development.

### Importing backend-specific tables

Instead of referring to `core` in the import statement,
we use the name of the backend.

For example, for TPP-specific tables,
we use `tpp` in the import statement:

```python
from ehrql.tables.beta.tpp import addresses, patients
```

:spiral_notepad: In this example,
the `addresses` table is specific to the TPP backend.
The `patients` table is a core ehrQL table.
We import both core and backend-specific tables within a single import statement.

:spiral_notepad: Read the page on the [ehrQL data schema](The-ehrQL-data-schema)
to learn how to understand which backend-specific tables are available,
and the data schema for those tables.

# What to read next

:fast_forward: [The ehrQL data schema](The-ehrQL-data-schema)