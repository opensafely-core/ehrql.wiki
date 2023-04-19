## Finding patient demographics

### Finding each patient's age

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import patients

        dataset = Dataset()
        dataset.age = patients.age_on("2023-01-01")

Alternatives:

        from datetime import date
        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import patients

        dataset = Dataset()
        dataset.age = patients.age_on(date(2023, 1, 1))

Or:

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import patients

        start_date = "2023-01-01"
        dataset = Dataset()
        dataset.age = patients.age_on(start_date)


### Finding each patient's age band

        from databuilder.ehrql import Dataset, case, when
        from databuilder.tables.beta.tpp import patients

        dataset = Dataset()
        age = patients.age_on("2023-01-01")
        dataset.age_band = case(
            when(age < 20).then("0-19"),
            when(age < 40).then("20-39"),
            when(age < 60).then("40-59"),
            when(age < 80).then("60-79"),
            when(age >= 80).then("80+"),
            default="missing",
        )


### Finding each patient's date of birth

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import patients

        dataset = Dataset()
        dataset.date_of_birth = patients.date_of_birth


### Finding each patient's date of death

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import patients

        dataset = Dataset()
        dataset.date_of_death = patients.date_of_death

Note that this value comes from the patient's EHR record.

There is generally a lag between the death being recorded in ONS data and appearing in the primary care record,
but the date itself is usually reliable when it appears.
By contrast, cause of death is often not accurate in the primary care record so we don't make it available to query here.

See XXX.


### Finding each patient's sex

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import patients

        dataset = Dataset()
        dataset.sex = patients.sex

The possible values are "female", "male", "intersex", and "unknown".



### Finding each patient's ethnicity

This is more complicated.  TODO.


## Finding attributes related to each patient's address as of a given date

### Finding each patient's IMD rank

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import addresses

        dataset = Dataset()
        dataset.imd = addresses.for_patient_on("2023-01-01").imd_rounded

The original IMD ranking is rounded to the nearest 100.
The rounded IMD ranking ranges from 0 to 32,800.

See [this code comment](XXX) about how we choose one address if a patient has multiple registered addresses on the given date.


### Finding each patient's IMD band

        from databuilder.ehrql import Dataset, case, when
        from databuilder.tables.beta.tpp import addresses

        dataset = Dataset()
        imd = addresses.for_patient_on("2023-01-01").imd_rounded
        dataset.imd_band = case(
            when(imd < 32844 * 1 / 5).then("1 (most deprived)"),
            when(imd < 32844 * 2 / 5).then("2"),
            when(imd < 32844 * 3 / 5).then("3"),
            when(imd < 32844 * 4 / 5).then("4"),
            when(imd < 32844 * 5 / 5).then("5 (least deprived)"),
            default="unknown"
        )

(Is this a candidate for a method on addresses?)


### Finding each patient's rural/urban classification

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import addresses

        dataset = Dataset()
        dataset.rural_urban = addresses.for_patient_on("2023-01-01").rural_urban_classification

The meaning of this value is as follows:

1 - Urban major conurbation
2 - Urban minor conurbation
3 - Urban city and town
4 - Urban city and town in a sparse setting
5 - Rural town and fringe
6 - Rural town and fringe in a sparse setting
7 - Rural village and dispersed
8 - Rural village and dispersed in a sparse setting


### Finding each patient's MSOA

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import addresses

        dataset = Dataset()
        dataset.msoa = addresses.for_patient_on("2023-01-01").msoa


### Finding multiple attributes of each patient's address

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import addresses

        dataset = Dataset()
        address = addresses.for_patient_on("2023-01-01")
        dataset.imd = address.imd
        dataset.rural_urban_classification = address.rural_urban_classification 
        dataset.msoa = address.msoa


## Finding attributes related to each patient's GP practice as of a given date


### Finding each patient's practice's pseudonymised identifier

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import practice_registrations

        dataset = Dataset()
        dataset.practice = practice_registrations.for_patient_on("2023-01-01").practice_pseudo_id


### Finding each patient's practice's STP

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import practice_registrations

        dataset = Dataset()
        dataset.stp = practice_registrations.for_patient_on("2023-01-01").practice_stp


### Finding each patient's practice's region

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import practice_registrations

        dataset = Dataset()
        dataset.region = practice_registrations.for_patient_on("2023-01-01").nuts1_region_name


### Finding multiple attributes of each patient's practice

        from databuilder.ehrql import Dataset
        from databuilder.tables.beta.tpp import practice_registrations

        dataset = Dataset()
        registration = practice_registrations.for_patient_on("2023-01-01")
        dataset.practice = registration.practice_pseudo_id
        dataset.stp = registration.practice_stp
        dataset.region = registration.nuts1_region_name


## Does each patient have an event matching some criteria?

### Does each patient have a clinical event matching a code in a codelist?

        from databuilder.ehrql import Dataset, codelist_from_csv
        from databuilder.tables.beta.tpp import clinical_events

        asthma_codelist = codelist_from_csv(XXX)

        dataset = Dataset()
        dataset.has_had_astha_diagnosis = clinical_events.where(
            clinical_events.snomedct_code.is_in(asthma_codelist)
        ).exists_for_patient()

### Does each patient have a clinical event matching a code in a codelist in a time period?

        from databuilder.ehrql import Dataset, codelist_from_csv
        from databuilder.tables.beta.tpp import clinical_events

        asthma_codelist = codelist_from_csv(XXX)

        dataset = Dataset()
        dataset.has_recent_astha_diagnosis = clinical_events.where(
            clinical_events.snomedct_code.is_in(asthma_codelist)
        ).where(
            clinical_events.date.is_on_or_between("2022-07-01", "2023-01-01")
        ).exists_for_patient()

### Does each patient have a medication event matching some criteria?

### Does each patient have a hospitalisation event matching some criteria?


## How many events does each patient have matching some criteria?


## What is the first/last event matching some criteria?

### What is the earliest/latest clinical event matching some criteria?

### What is the earliest/latest medication event matching some criteria?

### What is the earliest/latest hospitalisation event matching some criteria?

### What is the clinical event, matching some criteria, with the least/greatest value?


## Getting properties of an event matching some criteria

### What is the code of the first/last clinical event matching some criteria?

### What is the date of the first/last clinical event matching some criteria?

### What is the code and date of the first/last clinical event matching some criteria?


## Finding events occuring close in time to another event

### Finding the code of the first medication after the first clinical event matching some criteria

### etc
