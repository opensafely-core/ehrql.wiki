# Data Builder and ehrQL

:notebook: ehrQL was formerly a project called Data Builder.
We are in the process of renaming this project.
You may still see some references to the previous name.

# Prerequisites to follow this tutorial

:warning: Before you start using ehrQL, you need to have additional software installed:

* Docker
* opensafely-cli

:spiral_notepad: If you are already working on OpenSAFELY projects using cohort-extractor, then you should already have everything ready and you can skip to ["Check that you can run ehrQL"](#check-that-you-can-run-ehrql).

## Install Docker

Follow the [Docker installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/install-docker/).

## Install the opensafely-cli

Follow the [opensafely-cli installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/opensafely-cli/).

# Check that you can run ehrQL

Before we start working through examples, we can ensure that we have the `databuilder` Docker image ready to run our code.

At the command line, run:

```sh
opensafely exec databuilder:v0
```

If you have not already downloaded the `databuilder` Docker image, this may take a little time to download the Docker image, depending on your internet connection speed.

When the command completes, you should see a text help message that starts something like:

```
usage: databuilder [-h] [--version]
                   {generate-dataset,dump-dataset-sql,create-dummy-tables,generate-measures,test-connection}
                   ...

Generate datasets in OpenSAFELY
…
```

Was this command successful?

:heavy_check_mark: If you see this message, then everything is setup correctly and you can continue with the rest of this tutorial.\
:x: If this does not work or you get an error, please contact us and we can help you setup ehrQL (TODO: means of contact to be determined).

# Running ehrQL

ehrQL runs *dataset definitions* that specify a population to extract from data.

This tutorial will cover three options for running ehrQL:

1. Use `opensafely exec` to run a dataset definition *on your own computer with dummy data*
  * This is useful for initially developing a dataset definition, allowing you to see the resulting output from the dataset definition. 
2. Use a `project.yaml` pipeline to run a dataset definition *on your own computer, with dummy data*
  * This is useful for developing your entire OpenSAFELY project end-to-end.
3. Use a `project.yaml` pipeline to run a dataset definition *on the OpenSAFELY platform, with real data*
  * This is when your project is ready to be submitted.

# A minimal dataset definition

This page is not intended to explain dataset definitions, but we will use a very simple dataset definition here.

```py

```

# Guidance

To run ehrQL with your dataset definition, you 

* Via `opensafely exec` locally, with dummy data
* Via a `project.yaml` locally, with dummy data
* Via a `project.yaml` on the OpenSAFELY platform, with real data

# Running ehrQL

ehrQL can be run either directly via the opensafely-cli with `opensafely exec` or with 

# Running ehrQL  