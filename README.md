# demo-FL
Demo of FL with reproducible FL rounds and secure connections

## Instructions for Use

- See 'Work Instruction for Reproducibility' for detailed instructions.
- Linux OS is required with access to Nvidia GPU

## Basic Steps for Setup
### SERVER
On the server,
1. Clone this repo with git
2. Setup environment
    1. Setup python venv and activate 
    2. Install packages in pyproject.toml `>pip install -e .`
3. Setup Authentication
    1. See NOTES_AUTH.md ([SERVER] instructions)
    2. Start SuperLink server
3. Model versioning
    1. See NOTES_MODEL.md
    2. Start MLFlow server

### NODE
On each node,
1. Clone this repo with git
2. Setup environment
    1. Setup python venv and activate 
    2. Install packages in pyproject.toml `>pip install -e .`
    3. Initialize DVC: `>dvc init`
3. Dataset Versioning
    1. See NOTES_DVC.md
5. Setup Authentication
    1. See NOTES_AUTH.md ([NODE] instructions)
    2. Start SuperNode server


## Running FL round
On the server, specify connection config and capture output to log file.
```shell
flwr run secure_connection --stream > run.log
```
