# Prerequisites to following this tutorial

:warning: Before you start, you will need to have the following installed on the computer that you are working on:

* Docker
* opensafely-cli

:spiral_notepad: If you are already working on OpenSAFELY projects using cohort-extractor, then you should already have everything ready and you can skip to ["Check that you can run ehrQL"](#check-that-you-can-run-ehrql).

## Install Docker

Follow the [Docker installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/install-docker/).

## Install the opensafely-cli

Follow the [opensafely-cli installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/opensafely-cli/).

# Check that you can run ehrQL

the ehrQL Docker image

Before we start working through examples, we can ensure that we have the Docker image ready to run our code.

Run:

```sh
opensafely exec databuilder:v0
```

You should see a text help message that starts something like:

```
usage: databuilder [-h] [--version]
                   {generate-dataset,dump-dataset-sql,create-dummy-tables,generate-measures,test-connection}
                   ...

Generate datasets in OpenSAFELY
…
```

# Guidance

To run ehrQL with your dataset definition, you 

* Via `opensafely exec` locally, with dummy data
* Via a `project.yaml` locally, with dummy data
* Via a `project.yaml` on the OpenSAFELY platform, with real data

# Running ehrQL

ehrQL can be run either directly via the opensafely-cli with `opensafely exec` or with 