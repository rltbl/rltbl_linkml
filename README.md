# Relatable - LinkML

Convert a [LinkML](https://github.com/linkml/linkml) schema to a [Relatable](https://github.com/rltbl/relatable) schema.

## Requirements

* [Relatable](https://github.com/rltbl/relatable)
* [LinkML](requirements.txt)

## Setup

1. Clone the repository.

        git clone https://github.com/rltbl/rltbl_linkml.git

2. Install the package (usually in a [virtual environment](https://docs.python.org/3/library/venv.html)).

        pip3 install .

## Usage

```shell
python3 -m rltbl_linkml.linkml2rltbl --help
```

## Convert LinkML Schema to Relatable Schema

```shell
python3 -m rltbl_linkml.linkml2rltbl test/linkml_input/vaccine/vaccine.yaml --output linkml2rltbl_output
```

Initialize a database with the converted schema:

```shell
rltbl init linkml2rltbl_output/schema/table.tsv
```

### Run Test Suite

This will generate rltbl tables in the `test/rltbl_output` folder:

```shell
python3 -m test.test_linkml2rltbl
```
