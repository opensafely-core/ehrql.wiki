# Installation and setup

This page contains instructions for:

* installing the necessary prerequisites for running ehrQL on your own computer;
* checking that ehrQL is working correctly;
* downloading a directory of dummy data that we will use
  for demonstrations in the rest of the documentation

## Installing the prerequisites

:computer: Before you start using ehrQL,
you need to have additional software installed:

* Docker
* opensafely-cli

If you are already working on OpenSAFELY projects using cohort-extractor,
then you should have these installed
and you can skip to [Check that you have the latest version of opensafely-cli](#check-that-you-have-the-latest-version-of-opensafely-cli).

You will also need to be comfortable using the command-line interface on your system.
All the commands given here are to be entered at the command-line.

For Linux or macOS, this is usually provided by a program called Terminal.
For Windows, this might be the Command Prompt, PowerShell or Anaconda Prompt,
depending on what you prefer.

### Install Docker

Follow the [Docker installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/install-docker/).

### Install the opensafely-cli

Follow the [opensafely-cli installation guidance in the OpenSAFELY documentation](https://docs.opensafely.org/opensafely-cli/).

## Check that you have the latest version of opensafely-cli

:computer: At the command-line, run:

```
opensafely upgrade
```

This should either upgrade the version of opensafely-cli that you have,
or tell you that you have the latest version.

## Check that you can run ehrQL

Before we start working through any examples,
we will ensure that you have everything ready to run ehrQL.

:computer: At the command-line, run:

```
opensafely exec ehrql:v0
```

`opensafely exec` the `ehrql` OpenSAFELY Docker image.
If you have not already downloaded the `ehrql` OpenSAFELY Docker image,
this may take a little time before the command completes,
depending on your internet connection speed.

When the command completes,
you should see a text help message that starts something like:

```
usage: ehrql [-h] [--version]
                   {generate-dataset,dump-dataset-sql,create-dummy-tables,generate-measures,sandbox,test-connection} ...


:spiral_notepad: This command does not specify anything for ehrQL to do as yet.

Generate datasets in OpenSAFELY
...
```

:grey_question: Check the output that you got from running the command.
Did you see something similar?

:heavy_check_mark: If you see the help text as above,
then everything is set up correctly.
You can continue with the rest of this tutorial.\
:x: If you do not see similar help text to above or you get an error,
please [contact us](getting-help)
and we can help you get started.

## Downloading some dummy data

Before running queries against real data in an OpenSAFELY backend,
you can test your queries against dummy data on your own computer.

In the rest of this documentation,
we will use the same small set of dummy data.

:computer: Begin by creating a new directory on your computer and call it `learning-ehrql`.

:spiral_notepad: Any instructions in the documentation
that tell you to run a command from the command-line
will assume that you are in this `learning-ehrql` directory.
You will need to change directory to that directory before running commands.

:computer: Retrieve the sample dummy data files for use in this tutorial:
1. Download [this zip file](https://github.com/opensafely-core/ehrql-example-data/archive/refs/heads/main.zip).
2. Create a new directory inside `learning-ehrql` called `example-data`.
3. Inside the zip file are several CSV files. Extract the CSV files to the `example-data` directory.

:warning: Some zip extraction software may nest extracted files inside an additional directory.

### Check all the files are in the correct place

:warning: Before continuing to learn more about [running ehrQL](running-ehrql),
check that you have the following structure for your files:

        learning-ehrql
         └─ example-data
             ├─ addresses.csv
             ├─ clinical_events.csv
             ├─ medications.csv
             ├─ ons_deaths.csv
             ├─ patients.csv
             └─ practice_registrations.csv

# What to read next

:fast_forward: [Running ehrQL](running-ehrql)