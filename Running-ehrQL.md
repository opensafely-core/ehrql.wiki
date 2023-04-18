# Prerequisites to following this tutorial

You will need to have the following installed:

* Docker
* opensafely-cli

If you are already able to

# Checking everything works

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