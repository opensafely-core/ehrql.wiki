# Important ehrQL concepts

ehrQL is a language for querying EHR data.
In particular, it is designed for queries that return information in tabular form
about a subset (the population) of the patients in a particular EHR database,
with one row per patient in the population,
and one column per feature of interest (eg x, y, z).
We call these tabular results a dataset.

You write a dataset definition, which defines the query, in a Python file,
and then use the opensafely command line tool to run the query against either dummy data or real patient data.

An OpenSAFELY backend makes a number of tables of data available.
These are documented XXX.

This document explains several important concepts that you should understand
in order to write a dataset definition.
You will also find several examples of ehrQL in XXX.

## An example dataset definition

Here is a very short dataset definition:
```python
        from databuilder.ehrql import Dataset, codelist_from_csv
        from databuilder.tables.examples.tutorial import patients, prescriptions

        dataset = Dataset()

        dataset.define_population(patients.date_of_birth.year >= 2000)

        asthma_codes = codelist_from_csv("codelists/asthma.csv")
        latest_asthma_med = (
            medications.where(medications.code.is_in(asthma_codes))
            .sort_by(medications.date)
            .last_for_patient()
        )

        dataset.asthma_med_date = latest_asthma_medication.date
        dataset.asthma_med_code = latest_asthma_medication.code
```
When this dataset definition is run, it produces a table of data containing two columns,
`asthma_med_date` and `asthma_med_code`.
The table contains rows only for patients born in or after the year 2000.

We will break down how it works below, but before we do that,
we need to explain four important related types of object.

## Core types of object

### Series

A series represents a column of data, and there are two types: patient series and event series.
A series either represents a column in a backend table,
or some columnar data that has been derived by transforming one or more columns in one or more backend tables.

#### Patient series

A patient series represents a column of data where there is no more than one value per patient.

For instance, a patient series containing dates of birth might look like:

| patient | date_of_birth |
|-|-|
| 1 | 1980-01-01 |
| 2 | 1990-02-02 |
| 3 | 2000-03-03 |
| 4 | 2010-04-04 |

#### Event series

An event series represents a column of data where there can be multiple values per patient.

For instance, an event series containing medications dates might look like:

| patient | date_of_medication |
|-|-|
| 1 | 2018-01-01 |
| 2 | 2019-02-02 |
| 2 | 2020-03-03 |
| 4 | 2021-04-04 |
| 4 | 2022-05-05 |
| 4 | 2023-06-06 |

### Frames

A frame represents a table of data, and contains one or more series.
A frame either represents a backend table,
or some tabular data that has been derived by transforming data from one or more backend tables.

#### Patient frames

A patient frame represents a table of data where there is no more than one row per patient.

For instance, a patient frame containing demographic data might look like:

| patient | date_of_birth | sex |
|-|-|-|
| 1 | 1980-01-01 | F |
| 2 | 1990-02-02 | M |
| 3 | 2000-03-03 | F |
| 4 | 2010-04-04 | M |

#### Event frames

An event frame represents a table of data where there can be multiple rows per patient.

For instance, an event frame containing medication data might look like:

| patient | date | dmd_code |
|-|-|-|
| 1 | 2018-01-01 | 9207411000001106 |
| 2 | 2019-02-02 | 39695411000001103 |
| 2 | 2020-03-03 | 39695411000001103 |
| 4 | 2021-04-04 | 9207411000001106 |
| 4 | 2022-05-05 | 39695411000001103 |
| 4 | 2023-06-06 | 9207411000001106 |


### Datasets

A dataset can be thought of as containing multiple patient series.
As such, the challenge is to transform the backend tables
(which are all either event frames or patient frames)
into one or more patient series that we can then add to a dataset definition.


## Transformations

The following examples make use of a patient frame called `demographics`,
containing the following data:

| patient | date_of_birth | sex |
|-|-|-|
| 1 | 1980-01-01 | F |
| 2 | 1990-02-02 | M |
| 3 | 2000-03-03 | F |
| 4 | 2010-04-04 | M |

and an event frame called `medications`,
containing the following data:

| patient | date | dmd_code | dmd_name |
|-|-|-|-|
| 1 | 2018-01-01 | 9207411000001106 | Salbutamol |
| 2 | 2019-02-02 | 39695411000001103 | Atorvastatin |
| 2 | 2020-03-03 | 39695411000001103 | Atorvastatin |
| 4 | 2021-04-04 | 9207411000001106 | Salbutamol |
| 4 | 2022-05-05 | 39695411000001103 | Atorvastatin |
| 4 | 2023-06-06 | 9207411000001106 | Salbutamol |

### Transforming a frame into a series

Transforming an event frame or a patient frame into an event series or a patient series is straightforward:
we select the column using Python’s attribute lookup notation.

We can transform the `demographics` patient frame into a patient series like this:

        demographics.date_of_birth

### Transforming an event frame into a patient frame

Transforming an event frame into a patient frame involves selecting one row per patient.
We do this in two steps:
first we choose one or more columns of the event frame to sort on,
and then we pick either the first or last row for each patient.

We can transform the `medications` event frame into a patient frame
containing just the earliest medication for each patient like this:

        medications.sort_by(medications.date).first_for_patient()

### Transforming an event frame into another event frame

An event frame can also be transformed into another event frame
by filtering for rows that do or do not match a given condition.

We can transform the `medications` event frame into another event frame
containing just the rows for Salbutamol like this:

        medications.where(medications.dmd_code == 9207411000001106)

Alternatively we can transform the `medications` event frame into another event frame
containing all rows except the rows for Salbutamol like this:

        medications.except_where(medications.dmd_code == 9207411000001106)

### Transforming one series into another

Finally, there are many ways a series can be transformed to produce another series.
We describe some of the most important and useful ways here.

TODO

## Explaining the example

We're now in a position to explain our example dataset definition.

To begin with, we import the Python objects that we'll need.

        from databuilder.ehrql import Dataset, codelist_from_csv
        from databuilder.tables.examples.tutorial import patients, prescriptions

Next, we create a dataset object.
Don't worry about exactly what this line does!

        dataset = Dataset()

Now, we defined the population of our dataset.
This can be broken down.

* `patients.date_of_birth` transforms the `patients` patient frame into a series containing dates
* `patients.date_of_birth.year` transforms this series into a series containing years
* `patients.date_of_birth.year >= 2000` transforms this series into a series containing boolean values
* `dataset.define_population(s)` tells ehrQL that our dataset's population is only the
  patients whose value in the series `s` is `True`.

So in this case,
our dataset's population is the patients born in or after the year 2000.

        dataset.define_population(patients.date_of_birth.year >= 2000)

We're interested in asthma medications,
so we need to load the codelist from a CSV file.
See XXX for more about managing codelists.

        asthma_codes = codelist_from_csv("codelists/asthma.csv")

We can now filter the medications to just those for asthma, and pick the latest.
Again, this can be broken down.

* `medications.code` transforms the `medications` event frame into an event series containing codes
* `medications.code.is_in(asthma_codes)` transforms this event series into an event series containing boolean values
* `medications.where(medications.code.is_in(asthma_codes))` transforms the `medications` event frame into another event frame containing just rows for asthma medications
* `f.sort_by(medications.date).last_for_patient()` transforms the event frame `f` into a patient frame

        latest_asthma_med = (
            medications.where(medications.code.is_in(asthma_codes))
            .sort_by(medications.date)
            .last_for_patient()
        )

Finally, we can transform this patient frame into two patient series,
which we can then add to our dataset.

        dataset.asthma_med_date = latest_asthma_medication.date
        dataset.asthma_med_code = latest_asthma_medication.code