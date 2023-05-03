Different data backends may provide different data tables.

The tables that are available for use in ehrQL
depend on which data backend that you will access.

We can consider two kinds of table:

* core tables
* backend-specific tables

## Core tables

So far in this documentation,
we have been querying the _core_ tables.

The core tables are intended to be compatible with multiple different backends.

If you use only the core tables,
then your ehrQL query will be compatible with different backends.

You import the core tables with statements like

```python
from ehrql.tables.beta.core import patients, medications
```

where the `ehrql.tables.beta.core` specifies that we are using the core tables.

## Backend-specific tables



# What to read next

:fast_forward: [The ehrQL data schema](The-ehrQL-data-schema)