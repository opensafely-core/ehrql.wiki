# Data Builder and ehrQL

:notebook: ehrQL was formerly a project called Data Builder.
We are in the process of renaming Data Builder to ehrQL.
You may still see some references to the previous name.

# Prerequisites to follow this tutorial

:warning: Before you start using ehrQL,
you need to have additional software installed:

* Docker
* opensafely-cli

:spiral_notepad: If you are already working on OpenSAFELY projects using cohort-extractor,
then you should already have everything ready
and you can skip to ["Check that you can run ehrQL"](#check-that-you-can-run-ehrql).

## Install Docker

Follow the [Docker installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/install-docker/).

## Install the opensafely-cli

Follow the [opensafely-cli installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/opensafely-cli/).

# Check that you can run ehrQL

Before we start working through any examples,
we can ensure that we have everything ready to run ehrQL.

At the command line, run:

```sh
opensafely exec databuilder:v0
```

:notebook: This command does not specify anything for ehrQL to do as yet.
As a result, it should show ehrQL's help text.

:notebook: If you have not already downloaded the `databuilder` Docker image,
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

:question: Did this command run as expected for you?

:heavy_check_mark: If you see the help text as above,
then everything is setup correctly and you can continue with the rest of this tutorial.\
:x: If this does not work or you get an error,
please contact us
and we can help you setup ehrQL
(TODO: means of contact to be determined).

# Running ehrQL

To use ehrQL,
you write a *dataset definition* that specifies a population to extract from data.

This tutorial will cover three options for running ehrQL to extract data:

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

# Required files for this tutorial

To follow this tutorial, we require:

* a dataset definition
* a project pipeline file
* dummy data

## A minimal dataset definition

This page is not intended to explain dataset definitions.
Information on dataset definitions is elsewhere (TODO: link).
We will only use a very simple dataset definition here.

```py

```

Create a new directory that you use for relevant tutorial files.
Copy and paste the dataset definition above into a file called `running_ehrql_dataset_definition.py`

## A minimal project pipeline file

This page is not intended to explain `project.yaml` pipeline files.
Information on the `project.yaml` file is elsewhere (TODO: link).
We will only use a very simple pipeline file here.

```yaml
TODO
```

## Dummy data

```csv
TODO
```
:notebook: While here we have provided an example to give a deterministic output,
it is possible to generate your own dummy data.

# 