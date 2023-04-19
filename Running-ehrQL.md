# Data Builder and ehrQL

:warning: ehrQL was formerly a project called Data Builder.
We are in the process of renaming Data Builder to ehrQL.
You may still see some references to the previous name.

:hammer: **TODO: maybe move this to the main introduction page.
It is here because the Docker image is still called `databuilder`.**

# What this tutorial covers

From this tutorial,
you will learn how to:

* setup ehrQL on your own computer
* check that ehrQL is working correctly
* run ehrQL dataset definitions against dummy data to generate output populations

The computer icon :computer: indicates instructions for you to follow on your computer.\
The notepad icon :spiral_notepad: indicates additional information.

# Prerequisites to follow this tutorial

:computer: Before you start using ehrQL,
you need to have additional software installed:

* Docker
* opensafely-cli

If you are already working on OpenSAFELY projects using cohort-extractor,
then you should already have everything ready
and you can skip to ["Check that you can run ehrQL"](#check-that-you-can-run-ehrql).

You will also need to be comfortable using the command-line interface on your system.
All the commands given here are to be entered at the command-line.

For Linux or macOS, this is usually provided by a program called Terminal.
For Windows, this might be the Command Prompt, PowerShell or Anaconda Prompt,
depending on what you prefer.

## Install Docker

Follow the [Docker installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/install-docker/).

## Install the opensafely-cli

Follow the [opensafely-cli installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/opensafely-cli/).

# Check that you can run ehrQL

Before we start working through any examples,
we will ensure that you have everything ready to run ehrQL.

:computer: At the command-line, run:

```
opensafely exec databuilder:v0
```

:spiral_notepad: This command does not specify anything for ehrQL to do as yet.
As a result, it should show ehrQL's help text.

If you have not already downloaded the `databuilder` Docker image,
this may take a little time to download the Docker image, depending on your internet connection speed.

When the command completes,
you should see a text help message that starts something like:

```
usage: databuilder [-h] [--version]
                   {generate-dataset,dump-dataset-sql,create-dummy-tables,generate-measures,test-connection}
                   ...

Generate datasets in OpenSAFELY
…
```

:computer: Check the output that you got from running the command.

:heavy_check_mark: If you see the help text as above,
then everything is setup correctly.
You can continue with the rest of this tutorial.\
:x: If you do not see similar help text to above or you get an error,
please [[contact us|Getting-help-with-ehrQL]]
and we can help you get started.

# Required files for this tutorial

To use ehrQL,
you write a *dataset definition* that specifies a population to extract from data.

To follow this tutorial, you need:

* dummy data, to provide data to work with while developing your research code on your own computer
* a `project.yaml` pipeline file, to specify the steps in an OpenSAFELY project
* a dataset definition, to specify the population to extract

:computer: Begin by creating a new directory on your computer that will hold the files that we will subsequently store.
Name the directory as `ehrql-installation-tutorial`

## Dummy data

:warning: This data is fictitious.

:computer: Within your `ehrql-installation-tutorial` directory, create a directory called `example-data`

:spiral_notepad: We have provided dummy data to give deterministic and reproducible output.
If no dummy data is provided,
ehrQL [[randomly generates dummy data|ehrQL-in-OpenSAFELY-Projects#dummy-data]]
and runs the dataset definition against that data.

### Patient table

:computer: Copy and paste the dummy patient CSV data below into a file called `patients.csv`
that is stored in the `example-data` directory.

```csv
patient_id,date_of_birth,sex
1,1980-05-01,male
2,2005-10-01,female
3,1946-01-01,male
4,1920-11-01,male
5,2010-04-01,male
6,1999-12-01,female
7,2000-01-01,male
```

### Medications table

:computer: Copy and paste the dummy medication CSV data into a file called `medications.csv`
that is stored in the `example-data` directory.

:spiral_notepad: The `dmd_code` values are entirely fictitious,
and have no meaning.

```csv
patient_id,dmd_code
1,111111
1,222222
2,111111
3,123456
4,123456
5,123456
5,111111
6,111111
7,111111
```

## A minimal project pipeline file

This page is not intended to explain `project.yaml` pipeline files.
We will only use a very simple pipeline file here.
:spiral_notepad: See the OpenSAFELY documentation for more on the [`project.yaml` pipeline](https://docs.opensafely.org/actions-pipelines/).

What a pipeline file does is specify *actions* for OpenSAFELY to run.
Actions are logical units of data extraction and analysis. 

:spiral_notepad: See the OpenSAFELY documentation for [more explanation of actions](https://docs.opensafely.org/actions-intro/).

For this pipeline file, we specify a single action to run the example ehrQL dataset definition:

```yaml
version: "3.0"

expectations:
  population_size: 3000

actions:
  extract_medication_code_123456:
    run: databuilder:v0 generate-dataset "./dataset_definition.py" --dummy-tables "example-data/" --output "outputs/dataset_definition.csv"
    outputs:
      highly_sensitive:
        population: outputs/dataset_definition.csv

```

:computer: Copy and paste the project pipeline above into a file called `project.yaml`
that is stored in your `ehrql-installation-tutorial` directory.

:spiral_notepad: The `expectations` key is not used here by ehrQL,
but, due to a current limitation of the existing `project.yaml` file format,
is required.

:spiral_notepad: The command being run is [explained in full below](#what-each-part-of-this-command-does).
 
## A minimal dataset definition

Dataset definitions are written in the Python language.

We will only use a very simple dataset definition here.
This page is not intended to explain dataset definitions.

:spiral_notepad: There is a [[further explanation of dataset definitions|Dataset-definition,-patient-population-and-features]]
that you can refer to.

```py
from databuilder.codes import DMDCode
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import medications, patients

dataset = Dataset()

year_of_birth = patients.date_of_birth.year
dataset.define_population(year_of_birth >= 2000)

dataset.sex = patients.sex
dataset.was_prescribed_item_123456 =(
    medications.where(medications.dmd_code == DMDCode("123456")).exists_for_patient()
)
```

:computer: Copy and paste the dataset definition above into a file called `dataset_definition.py`
that is stored in your `ehrql-installation-tutorial` directory.

### Explanation of the dataset definition

:spiral_notepad: This dataset definition selects patients that meet **both** of the following criteria:

* a year of birth of 2000 or later
* have a dm+d (Dictionary of medicines and devices) code of `123456` recorded

## Expected output

In the following section,
we will run ehrQL to generate an output CSV.

When the provided dataset definition is run with the provided dummy data,
the output should be created for you in the `outputs` directory.
The output filename is `dataset_definition.csv` and the content should be as follows:

```csv
patient_id,sex,was_prescribed_item_123456
2,female,F
5,male,T
7,male,F
```

### Explanation of the output

Refer back to the dummy data CSVs for patients and medications.
You will see that:

* the patients included in this output population are those with a date of birth of 2000 or later
* the `was_prescribed_item_123456` value is based on
  whether there are any rows with a `dmd_code` of `123456`
  in the `medications.csv`;
  if there are any rows with `123456` in that data,
  then the value is `T` (true),
  otherwise the row is `F` (false)
* the only patient for which the date of birth is 2000 or later
  *and* there is a recorded `123456` code is the patient with `patient_id` 5.
 
# Check all the tutorial files are in the correct place

Before continuing to run ehrQL,
check that you have the following structure for your files:

```
ehrql-installation-tutorial
├── dataset_definition.py
├── example-data
│   ├── patients.csv
│   └── medications.csv
└── project.yaml
```

# Running ehrQL

This tutorial describes three options for running ehrQL to extract data:

1. Use `opensafely exec` to run a dataset definition
   *on your own computer with dummy data*
     * This is useful for initially developing a dataset definition,
       allowing you to see the resulting output from the dataset definition. 
2. Use a `project.yaml` pipeline to run a dataset definition
   *on your own computer, with dummy data*
     * This is useful for developing your entire OpenSAFELY project end-to-end.
3. Use a `project.yaml` pipeline to run a dataset definition
   *on the OpenSAFELY platform, with real data*
     * This is when your project is ready to be submitted.

## 1. On your own computer: running `opensafely exec` with dummy data

`opensafely exec` does not require a `project.yaml`
Instead, we specify the full ehrQL command at the command-line,
just as we did in the `project.yaml`.

:computer: From the `ehrql-installation-tutorial` directory,
use the command below to run your dataset definition with ehrQL.

```
opensafely exec databuilder:v0 "./dataset_definition.py" generate-dataset --dummy-tables "example-data/" --output "./outputs/dataset_definition.csv"
```

:hammer: **TODO: Should we refer to `.csv.gz` files instead of `.csv`? It's better practice, but means an additional explanation of how to open the output file to check it.**\
:hammer: **TODO: Does this `opensafely exec` method work? I get permissions errors, but that could be my Docker setup.**

### What each part of this command does

* `opensafely exec databuilder:v0` uses the OpenSAFELY CLI to run ehrQL.
* `"./dataset_definition.py"` specifies the name of the dataset definition to use.
* `generate-dataset` instructs ehrQL to generate a population output from the dataset definition.
* `--dummy-tables "example-data/"` specifies that the dummy CSV input data is in the `example-data/` directory
  * :spiral_notepad: If the `--dummy-tables` option is omitted, [[randomly generated data will be used instead|ehrQL-in-OpenSAFELY-Projects#dummy-data]].
* `--output "./outputs/dataset_definition.csv"` specifies the location of the output population CSV
  as the file `dataset_definition.csv` stored in the `outputs` directory 

### What you should see when you run the command

You should see text displayed similar to this:

```
2023-04-19 08:53:41 [info     ] Compiling dataset definition from dataset_definition.py [databuilder.main
]                                                                                                        
2023-04-19 08:53:41 [info     ] Generating dummy dataset       [databuilder.main]                        
2023-04-19 08:53:41 [info     ] Reading CSV data from example-data [databuilder.main]                    
2023-04-19 08:53:41 [info     ] Building dataset and writing results [databuilder.main]
```

:spiral_notepad: The date and time you see will differ from that here.

### The output file

The output should be stored in the `outputs` directory as `dataset_definition.csv`.
It should be identical to that shown [above](#expected-output).

## 2. On your own computer: `opensafely run` with dummy data

:computer: From the `ehrql-installation-tutorial` directory,
use the command below to run all of the actions
in `project.yaml`:

```
opensafely run run_all
```

In the `project.yaml`,
the specific action for extracting the data is called `extract_medication_code_123456`.
If we had multiple actions in `project.yaml`,
we can selectively run just one specific action via `opensafely run`.

:computer: From the `ehrql-installation-tutorial` directory,
use the command below to run the specific ehrQL action:

```
opensafely run extract_medication_code_123456
```

:spiral_notepad: In this particular case,
we only have a single action in `project.yaml`.
The two `opensafely run` commands therefore have the same effect
of running that single action.

### What you should see when you run the command

For both `opensafely run` commands,
whichever you run,
you should see text displayed similar to this:

```
Running actions: extract_medication_code_123456

jobrunner.run loop started
extract_medication_code_123456: Preparing your code and workspace files
…

extract_medication_code_123456: Extracting output file: outputs/dataset_definition.csv
extract_medication_code_123456: Finished recording results
extract_medication_code_123456: Completed successfully
extract_medication_code_123456: Cleaning up container and volume

=> extract_medication_code_123456
   Completed successfully

   log file: metadata/extract_medication_code_123456.log
   outputs:
     outputs/dataset_definition.csv  - highly_sensitive
```

:spiral_notepad: Some of the middle lines of this log have been omitted.

:spiral_notepad: The `extract_medication_code_123456.log` file in the `metadata` directory contains the ehrQL logs
that we saw when running `opensafely exec databuilder:v0`,
along with some additional information.

### The output file

The output should be stored in the `outputs` directory as `dataset_definition.csv`.
It should be identical to that shown [above](#expected-output).

## 3. On the OpenSAFELY platform, running the `project.yaml` with real data

This particular dataset definition is not intended to solve a useful problem.

When working on a useful dataset definition and project for research,
you can submit your project to run against real data via the OpenSAFELY jobs site.

:warning: When running the dataset definition on the OpenSAFELY platform,
we would not get the expected output as listed above.
Instead, we would get an output based on real patient data.

To submit a project to the OpenSAFELY platform to run against real data,
refer to the [existing OpenSAFELY documentation on using the OpenSAFELY jobs site](https://docs.opensafely.org/jobs-site/).