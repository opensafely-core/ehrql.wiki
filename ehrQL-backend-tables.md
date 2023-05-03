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

Import the core tables with statements like

```python
from ehrql.tables.beta.core import patients, medications
```

where the `ehrql.tables.beta.core` specifies that we are using the core tables.

Read the page on the [ehrQL data schema](The-ehrQL-data-schema)
to learn how to understand what tables are available,
and the data schema for those tables.
  
## Backend-specific tables

Different data backends may opt to provide additional data tables other than the core tables.
You may wish to access these tables if the core tables are not sufficient
to answer the research question of interest.

When using backend-specific tables in a dataset definition,
your dataset definition will be only compatible with that backend.

:warning: You run an ehrQL dataset definition against a single backend at a time.
It is not possible to access tables from multiple different backends
in a single dataset definition.

### Importing backend-specific tables

You import the table

### Accessing core tables

For convenience, it is possible to access the core tables through

Instead of:

```python
from ehrql.tables.beta.core import patients
from ehrql.tables.beta.tpp import addresses
```

you can shorten this to:

```python
from ehrql.tables.beta.tpp import addresses, patients
```

# What to read next

:fast_forward: [The ehrQL data schema](The-ehrQL-data-schema)