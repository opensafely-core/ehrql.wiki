## Finding the job details and checking out the project

It's possible to recreate and execute the same SQL (with caveats) run by a given production job on your local machine.

The first step is to find the details of the job on Job Server e.g. see [this job here](https://jobs.opensafely.org/impact-and-inequalities-of-winter-pressures-in-primary-care-providing-the-evidence-base-for-mitigation-strategies/post-infection-outcomes/25936/tr53khdjxtzltja5/).

The specific things we're interested in are the backend, repo, action name, commit, and the command run:

<img width="804" height="397" alt="image" src="https://github.com/user-attachments/assets/62787e49-14e6-4156-8054-dd1e481ce1ed" />

The "Git commit hash" link will give you the repo and the full commit so you can checkout the project locally:
```sh
git clone git@github.com:opensafely/post-infection-outcomes.git
cd post-infection-outcomes
git checkout 8d29441f7429cd4e613dc0f4994a661f3a843590
```


## Generating the SQL

Assuming you've got a local ehrQL development environment set up and have activated the venv, you can then dump the SQL from this job using:
```sh
ehrql generate-sql --backend tpp --output query.sql \
  analysis/dataset_definition.py \
  -- --season_start 2019-09-01 --season_end 2020-01-31 --infection_type Influenza
```

This writes a load of SQL to a file called `query.sql` which will be _very similar to_ the SQL which ran in production, with a couple of important caveats.


### Reproducing permissions

We don't need to set any specific permissions in order to run `dump-dataset-sql`. However the permissions the job ran with can affect the population it is able to access which will affect the queries it runs. You can supply permissions locally using the `EHRQL_PERMISSIONS` environment variable, but first you need to work out what permissions it ran with.

We don't currently provide this in an easily accessible fashion. If you have access to the RAP Controller then you can fish it out of the database as follows:
```sh
ssh dokku4.ebmdatalab.net
dokku enter rap-controller service sqlite3 -readonly /storage/db.sqlite \
  "SELECT json_extract(definition, '$.env.EHRQL_PERMISSIONS') FROM tasks WHERE id LIKE 'tr53khdjxtzltja5%'"
```
(The final string there is the job ID `tr53khdjxtzltja5` followed by a `%` character.)

In the case of the job above these would look like this: `["include_ndoo", "include_gp_unactivated"]`

You can supply these to ehrQL and then accurately reproduce the population queries:
```sh
EHRQL_PERMISSIONS='["include_ndoo", "include_gp_unactivated"]' \
  ehrql generate-sql --backend tpp --output query.sql \
    analysis/dataset_definition.py \
    -- --season_start 2019-09-01 --season_end 2020-01-31 --infection_type Influenza
```


### Running action dependencies

A second problem is that sometimes the dataset definition itself reads data produced by previous steps in the analysis. The symptom of this is that when you try to run it you get errors about missing files. You can generally deal with this by using the local OpenSAFELY tooling to run the action which will automatically run any required previous steps. For the example above, this would mean running:
```sh
uvx opensafely run generate_dataset_2019_20_flu
```

Note this might take quite a long time, especially the first time you run it as it has to pull down large Docker images. But you don't actually need to wait for the `generate_dataset_2019_20_flu` action itself to finish, just its dependencies. Once they've finished running you should be able to run the ehrQL commands without error.


## Executing the SQL locally

As well as inspecting the SQL it's possible to simulate the full ehrQL job by executing it against a local database. This will have a table structure mirroring the production one but all the tables will be empty. Although this won't produce any results it's often enough to reproduce errors due to problematic SQL.

To set up the database we use the `just create-tables` command in the ehrQL repo. We need to know the name of the database engine and the location of schema for the particular backend. To set up the TPP backend we'd use the command:
```sh
just create-tables mssql tests/backend_schemas/tpp/schema.py
```

This will produce output including a `DATABASE_URL`:
```
=> Created tables in `mssql` test database from: tests/backend_schemas/tpp/schema.py

DSN for ehrQL:
  DATABASE_URL='mssql://sa:Your_password123!@localhost:32783/test'
```

You can then run the `generate-dataset` command exactly as it was specified in production (noting the point about the permissions specification above):
```sh
OPENSAFELY_BACKEND=tpp \
DATABASE_URL='mssql://sa:Your_password123!@localhost:32783/test' \
TEMP_DATABASE_NAME=temp_tables \
EHRQL_PERMISSIONS='["include_ndoo", "include_gp_unactivated"]' \
  ehrql generate-dataset analysis/dataset_definition.py \
    --output output/dataset_2019_20_flu.csv.gz \
    -- --season_start 2019-09-01 --season_end 2020-01-31 --infection_type Influenza
```


## Reproducing queries in bulk

If you need to automate this process to investigate the SQL for a large number of jobs then there is some tooling available here:

https://gist.github.com/evansd/a4a737b0effc6b6d5e74879c553a1a52