A dataset definition is a formal specification of the data that you want to extract from the [OpenSAFELY data sources](https://docs.opensafely.org/data-sources/).
In the dataset definition you can specify a `dataset` with:
- the patient population (e.g., all patients above the age of 45 with an unresolved diagnosis of hypertension) where each patient that matches the specifications is represented by one row in the dataset
- features of interest (e.g., age, latest systolic and diastolic blood pressure values) where each feature is represented by one column in the dataset.

> **Note** for researchers that are already familiar with earlier versions of OpenSAFELY. A *dataset definition* in  ehrQL is similar to a [*study definition*](https://docs.opensafely.org/study-def/#what-is-a-study-definition) in [cohort-extractor](https://docs.opensafely.org/actions-cohortextractor/).[OpenSAFELY data sources](https://docs.opensafely.org/data-sources/)