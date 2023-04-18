# Core Concepts

_no more than 7 concepts introduced_ 

* 1: ehrQL is a Python-based query language for electronic health record (EHR) data which you can run in openSAFELY to return a file with one row per patient and one column per feature of interest (e.g. age, BMI, number of prescriptions of a particular drug...)

* 2: Datasets, Populations, and Features
    * show the code for an executable minimal dataset definition by adding each concept line-by-line
    * `dataset = Dataset()` A dataset is a container for population(s) and features? 
    * `population = patients....` 
    * `age = ...`

* 3: What data can I access through ehrQL? _link to existing openSAFELY docs?_
    * Primary care EHR data such as patient demographics, medication events, other clinical events
    * Some data from secondary care
    * External data sets such as death data from ONS
    * full list [here]()

* 4: [How ehrQL fits in with a full openSAFELY project](ehrQL-in-OpenSAFELY-Projects.md)
    * pipeline and that it's defined using `project.yaml` _state that it exists without goint into detail and link to existing docs?_
    * dummy data
    * the real data
    * job server _state that it exists without goint into detail and link to existing docs?_
