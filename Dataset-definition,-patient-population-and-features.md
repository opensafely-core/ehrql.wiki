## Introduction

A dataset definition is a formal specification of the data that you want to extract from the [OpenSAFELY data sources](https://docs.opensafely.org/data-sources/).
In the dataset definition you can specify a `dataset` with:
- the patient population (e.g., all patients above the age of 45) where each patient that matches the specifications is represented by one row in the dataset
- patient _features_ of interest (e.g., age) where each feature is represented by one column in the dataset.

The dataset definitions are written in a language that runs on Python and was specifically designed to work with electronic healthcare records using OpenSAFELY: **ehrQL**.

## Minimal example dataset definition:

> TODO: EXPLAIN THIS LINE BY LINE, SHOW HOW TO RUN THIS WITH `opensafely exec`

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients
from datetime import date

dataset = Dataset()

dataset.age = date(2023, 4, 1) - patients.date_of_birth.year
dataset.define_population(dataset.age >= 45)
```

> TODO: ADD ONE MORE EXAMPLE WITH DATA FROM A DIFFERENT TABLE

## Specifying patient population and features of a dataset

A valid dataset definition must contain a dataset assigned to the name dataset. 
In this case, we have assigned `Dataset()` to the variable `dataset`. 
This creates an empty dataset. 
In subsequent steps, we specify the data from the available data tables that we wish to add to the dataset.

> TODO: ADD A NOTE THAT SAYS SOMETHING LIKE THIS

> **Note** for researchers that are already familiar with earlier versions of OpenSAFELY. A *dataset definition* in  ehrQL is similar to a [*study definition*](https://docs.opensafely.org/study-def/#what-is-a-study-definition) in [cohort-extractor](https://docs.opensafely.org/actions-cohortextractor/).[OpenSAFELY data sources](https://docs.opensafely.org/data-sources/)