## ehrQL error messages

ehrQL will give you an error message,
if an error is found in your dataset definition.
ehrQL error messages are shown as a [Python error report, known as a "traceback")](https://realpython.com/python-traceback/).
This is because ehrQL runs in Python.

These error messages can be confusing to read,
but they also give you lots of information to use to debug 
and fix your dataset definition.

## Python syntax errors

These can occur because Python has its own syntactic rules
that ehrQL code must also adhere to.

### Code indentation error

Python has quite particular rules about indentation. If a dataset definition contains indentation errors, 
the error message will tell you about them. For example, there is an indentation error in the following dataset.

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age = patients.age_on("2023-01-01")
 dataset.define_population(dataset.age > 16) # This line has incorrect indentation.
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Failed to import 'analysis/dataset_definition.py':

  File "/workspace/analysis/dataset_definition.py", line 6
    dataset.define_population(dataset.age > 16)
IndentationError: unexpected indent
```

The error message tells us that there is an indentation error, and also the line that 
the error occurred on.

```

#### Fixed dataset definition :heavy_check_mark:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age = patients.age_on("2023-01-01")
dataset.define_population(dataset.age > 16) # This line now has correct indentation.
```

### Forbidden variable names

Python has constraints on allowed variable names.
For example, a name — `age!` — with a non-alphanumeric character is invalid:

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age! = patients.age_on("2023-01-01") # age! is an invalid variable name.
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Failed to import 'analysis/dataset_definition.py':

  File "/workspace/analysis/dataset_definition.py", line 5
    dataset.age! = patients.age_on("2023-01-01") # age! is an invalid variable name.
               ^
SyntaxError: invalid syntax
```

#### Fixed dataset definition :heavy_check_mark:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age = patients.age_on("2023-01-01") # We have changed the invalid variable name, "age!", to a valid one, "age". 
```

## Common ehrQL errors

These errors are specific to ehrQL,
rather than Python.

### Forgetting to set a population

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age = patients.age_on("2023-01-01")
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Traceback (most recent call last):
  File "/opt/venv/bin/databuilder", line 8, in <module>
    sys.exit(entrypoint())
             ^^^^^^^^^^^^
  File "/app/databuilder/__main__.py", line 35, in entrypoint
    return main(sys.argv[1:], environ=os.environ)  # pragma: no cover
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/databuilder/__main__.py", line 75, in main
    function(**kwargs)
  File "/app/databuilder/main.py", line 61, in generate_dataset
    generate_dataset_with_dummy_data(
  File "/app/databuilder/main.py", line 99, in generate_dataset_with_dummy_data
    results = DummyDataGenerator(variable_definitions).get_results()
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/databuilder/dummy_data/generator.py", line 40, in __init__
    self.patient_generator = DummyPatientGenerator(
                             ^^^^^^^^^^^^^^^^^^^^^^
  File "/app/databuilder/dummy_data/generator.py", line 122, in __init__
    self.query_info = QueryInfo.from_variable_definitions(variable_definitions)
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/databuilder/dummy_data/query_info.py", line 163, in from_variable_definitions
    for node in walk_tree(variable_definitions["population"])
                          ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
KeyError: 'population'
```

A population has not been defined on the dataset.

#### Fixed dataset definition :heavy_check_mark:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age = patients.age_on("2023-01-01")
dataset.define_population(dataset.age > 16) # Here we have now defined a population for the dataset.
```

### Invalid variable name: `population` is a reserved name

There are a few constraints on variable names in ehrQL.

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.population = patients.age_on("2023-01-01") > 16)
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Traceback (most recent call last):
  File "/workspace/analysis/dataset_definition.py", line 6, in <module>
    dataset.population = patients.age_on("2023-01-01") > 16
    ^^^^^^^^^^^^^^^^^^
AttributeError: Cannot set variable 'population'; use define_population() instead
```

#### Fixed dataset definition :heavy_check_mark:

Define population with the `define_population` syntax:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.define_population(patients.age_on("2023-01-01") > 16)
```

Or rename the variable, if it is required as a separate output:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.over_16 = patients.age_on("2023-01-01") > 16
```

### Invalid variable name: `variables` is a reserved name

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.variables = patients.age_on("2023-01-01") > 16)
...
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Traceback (most recent call last):
  File "/workspace/analysis/dataset_definition.py", line 5, in <module>
    dataset.variables = patients.age_on("2023-01-01") > 16
    ^^^^^^^^^^^^^^^^^
AttributeError: 'variables' is not an allowed variable name
```
#### Fixed dataset definition :heavy_check_mark:

Rename the variable to something other than `variables`.

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
dataset.age_greater_than_16 = patients.age_on("2023-01-01") > 16)
...
```

### Invalid variable name: variable names must not start with underscores

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
age = patients.age_on("2023-01-01")
dataset.define_population(age > 16)
dataset._age = age
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Traceback (most recent call last):
  File "/workspace/analysis/dataset_definition.py", line 7, in <module>
    dataset._age = age
    ^^^^^^^^^^^^^
AttributeError: Variable names must start with a letter, and contain only alphanumeric characters and underscores (you defined a variable '_age')

```

#### Fixed data definition :heavy_check_mark:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
age = patients.age_on("2023-01-01")
dataset.define_population(age > 16)
dataset.age = age # _age variable renamed to remove the leading underscores.
```

### Re-defining a variable

In the following dataset definition, `dataset.age` is first defined as `age` and then defined again as `age1`.

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
age = patients.age_on("2000-01-01")
age1 = patients.age_on("2023-01-01")
dataset.define_population(age > 16) 
dataset.age = age
dataset.age = age1
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Traceback (most recent call last):
  File "/workspace/analysis/dataset_definition.py", line 9, in <module>
    dataset.age = age1
    ^^^^^^^^^^^
AttributeError: 'age' is already set and cannot be reassigned
```

#### Fixed dataset definition :heavy_check_mark:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
age = patients.age_on("2000-01-01")
age1 = patients.age_on("2023-01-01")
dataset.define_population(age > 16) 
dataset.age = age
dataset.age1 = age1 # The second age variable now has a unique name on the dataset
```

### Undefined variables

All variables set on a dataset must be defined; in the following dataset, `age` has been 
defined on its own, but has not been defined when set on the dataset:

#### Failing dataset definition :x:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
age = patients.age_on("2000-01-01")
dataset.define_population(age > 16) 
dataset.age
```

Run the dataset definition with:
```
opensafely exec ehrql:v0 analysis/dataset_definition.py
```

#### Error

```
Traceback (most recent call last):
  File "/workspace/analysis/dataset_definition.py", line 8, in <module>
    dataset.age
AttributeError: Variable 'age' has not been defined
```

#### Fixed dataset definition :heavy_check_mark:

```python
from databuilder.ehrql import Dataset
from databuilder.tables.beta.tpp import patients

dataset = Dataset()
age = patients.age_on("2000-01-01")
dataset.define_population(age > 16) 
dataset.age = age # dataset.age is now defined
```

### Trying to set a variable on a dataset that has more than one row per patient

#### Failing dataset definition :x:

#### Error

#### Fixed dataset definition :heavy_check_mark:

### Type errors in ehrQL expressions

### Trying to set a variable to a row rather than a value

### Trying to use keywords “and”, “or”, “not”

### Chaining comparisons

### Trying to perform arithmetic operations with an integer column and a float constant

### Calculate a date difference without specifying return units

### Trying to subtract/add constants to dates

### Incorrectly referencing a table column

### Specifying a default for `case` which is a different type to the values

### Using is_in without a container
