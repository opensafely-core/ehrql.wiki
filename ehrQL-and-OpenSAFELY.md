# ehrQL and OpenSAFELY

This page describes how ehrQL fits in with a full OpenSAFELY project.

In one sentence:

> Researchers develop an ehrQL query and analysis code on their own computers
> and test it against dummy data,
> before submitting it to the [OpenSAFELY](https://jobs.opensafely.org) jobs site
> to run it against real data in an OpenSAFELY backend.

## Project workflow summary

The workflow for a single study using ehrQL follows a similar
[set of steps to a study using cohort-extractor](https://docs.opensafely.org/workflow/).

In summary:

1) Create a Git repository from the template repository provided and clone it on your local machine.
2) Write a dataset definition in ehrQL that specifies what data you want to extract from the database.  **Only this step is specific to ehrQL.**
3) Develop analysis scripts using [dummy data](#dummy-data) in R, Stata, or Python to process and analyse the dataset(s) created by ehrQL.
4) Test the code by running the analysis steps specified in the [project pipeline](https://docs.opensafely.org/actions-pipelines/).
5) Execute the analysis on the [real data via OpenSAFELY's jobs site](#real-data). This will generate outputs on the secure server.
6) Check the output for disclosivity within the server, and redact if necessary.
7) Release the outputs on the jobs site.

## Dummy data

Because OpenSAFELY doesn't allow researchers direct access to patient data,
researchers must use dummy data for developing their analysis code on their own computer.

When an ehrQL action is executed on a researcher's computer (see [Running ehrQL](running-ehrql)),
ehrQL can generate random dummy data based on the properties of the tables used in the dataset definition.
Alternatively, users can also provide their own dummy data.

This allows the dataset definition to be checked for errors,
and produces dummy output data that can be used to test downstream actions that depend on the output of the ehrQL action.

## Real data

Executing a dataset definition against real data in an OpenSAFELY backend involves running the study on the
[OpenSAFELY jobs site](https://jobs.opensafely.org).
More information about the jobs site and and how to run a study can be found in the
[OpenSAFELY documentation](https://docs.opensafely.org/jobs-site/).