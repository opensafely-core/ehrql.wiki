# How does ehrQL fit into a full openSAFELY project?

## The project analysis workflow

The workflow for a single study using ehrQL follows a similar [set of steps to a study
using cohort-extractor](https://docs.opensafely.org/workflow/).

In summary:

1) Create a git repository from the template repository provided and clone it on your local machine. 
2) Write a Dataset Definition in ehrQL that specifies what data you want to extract from the database.**
3) Develop analysis scripts using [the dummy data](#dummy-data) in R, Stata, or Python to process and analyse
the dataset(s) created by ehrQL.
4) Test the code by running the analysis steps specified in the [project pipeline](#the-project-pipeline).
5) Execute the analysis on the [real data via OpenSAFELY's jobs site](#real-data). This will generate outputs on the secure server.
6) Check the output for disclosivity within the server, and redact if necessary.
7) Release the outputs on the jobs site.

**Only step 2 is specific to ehrQL.


## The project pipeline

The project pipeline is a system for executing your code using a series of actions i.e., a discrete analytical step within the analysis, each of which may depend on previous actions.

A pipeline is defined using a `project.yaml` file.
More detail about the `project.yaml` format can be found in the [documentation](https://docs.opensafely.org/actions-pipelines/).

Extracting a dataset using ehrQL comprises one (or more) of these pipeline steps. Below is an
example ehrQL action, defined in a `project.yaml`:

```
version: '3.0'

actions:

  generate_dataset:
    run: >
      databuilder:v0 generate_dataset
        --dataset-definition analysis/dataset_definition.py
        --output output/dataset.csv
    outputs:
      highly_sensitive:
        dataset: output/dataset.csv

```

## Dummy data

Because OpenSAFELY doesn't allow direct access to individual patient records, researchers must
use dummy data for developing their analytic code on their own computer.

When an ehrQL action is executed in a test run (by running the project pipeline without access
to the real data, or via `opensafely exec`), ehrQL will generate random dummy data based on the 
properties of the tables used in the dataset definition. This allows the dataset 
definition to be checked for errors, and produces dummy output data that can be used to test
upstream actions that depend on the output of the ehrQL action.

**Note:** Currently the generated dummy data cannot be customised.

You can also provide your own dummy data. This can take one of two forms:
  - dummy output: a single CSV file that will be validated and returned as the output from the
    ehrQL action. 
  - dummy tables: a path to a directory of CSV files (one per table), which will be used by
    ehrQL to execute the dataset definition. 

## Real data

Executing a dataset definition against real data involves running the study on the [OpenSAFELY
jobs site](https://jobs.opensafely.org). More information about the jobs site and and how to run a study can be found in the [OpenSAFELY documentation](https://docs.opensafely.org/jobs-site/).  
