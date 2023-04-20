# Supported output formats

The following output formats are supported:

## Recommended

* `.arrow` — Apache Arrow format
* `.csv.gz` — compressed CSV format

## Not recommended

* `.csv` — uncompressed CSV format 

:warning: The uncompressed CSV format is not recommended,
because this produces *much larger* files than the alternative formats.

## Not yet supported

* `.dta` and `.dta.gz` — Stata formats
  * There is an [open ehrQL issue](https://github.com/opensafely-core/ehrql/issues/794) discussing the addition of support for these formats.

# Selecting an output format

With ehrQL, …