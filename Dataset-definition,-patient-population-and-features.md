## Introduction

A dataset definition is a formal specification of the data that you want to extract from the [OpenSAFELY data sources](https://docs.opensafely.org/data-sources/).
In the dataset definition you can specify:
1. the patient population (e.g., all patients above the age of 45) where each patient that matches the specifications is represented by one row in the output dataset
2. patient features of interest (e.g., age) where each feature is represented by one column in the output dataset.

The dataset definitions are written in a language that runs on Python and was specifically designed to work with electronic healthcare records using OpenSAFELY: **ehrQL**.

> **Note** for researchers that are already familiar with earlier versions of OpenSAFELY. A *dataset definition* in  ehrQL is similar to a [*study definition*](https://docs.opensafely.org/study-def/#what-is-a-study-definition) in [cohort-extractor](https://docs.opensafely.org/actions-cohortextractor/).

## Minimal example dataset definition:

The example dataset definition below shows how a dataset definition for the examples in the introduction above might look like:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients
from datetime import date

# Create a variable with a date for later use
index_date = date(2023, 4, 1)

# Instantiate an empty dataset
dataset = Dataset()

# Calculate the age as of the index date and
# add this 'feature' to the dataset with the new column 'age'
dataset.age = index_date - patients.date_of_birth.year

# Specify that all patients need to be aged 45 or older
dataset.define_population(dataset.age >= 45)
```

In your OpenSAFELY project this dataset definition would be located in your `analysis/` subfolder in a file named `dataset_definition.py`.

## Specifying patient population and features of a dataset

A valid dataset definition must contain a dataset assigned to the name dataset. 
In the example above, we have assigned `Dataset()` to the variable `dataset`. 
This creates an empty dataset. 
In subsequent steps, we specify the data from the available data tables that we wish to add to the dataset.
For simplicity we only calculate the age of a patient here.
However, you can access features from multiple tables (see [here](https://github.com/opensafely-core/ehrql/blob/main/databuilder/tables/beta/tpp.py) for an overview) from the same dataset definition.
For example, in your dataset definition you can use features from the patients, clinical events, medications, or hospital admissions tables.

## Summary

- **Dataset definition**: `dataset = Dataset()` A dataset is a container for population(s) and features? 
- **Patient features**: These could be demographic or clinical characteristics (e.g., age, medications, hospital admissions, death) that can be defined in ehrQL using the available data (see [here](https://github.com/opensafely-core/ehrql/blob/main/databuilder/tables/beta/tpp.py))
- **Patient population**: The final population for further analysis can be specified using `dataset.define_population(criterion_1, criterion_2)`. In the example above we only use the specify that patients need to be aged 45 or older but it is possible to add multiple criteria here (e.g., patients with a hospital admission and a specific clinical diagnosis). 
