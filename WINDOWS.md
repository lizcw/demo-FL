# Running on Windows

## References
https://confluence.csiro.au/spaces/~coo400/pages/2147682156/Flower+Federated+Learning+Platform

https://flower.ai/docs/framework/tutorial-series-get-started-with-flower-pytorch.html

## Requirements
- Not windows as Ray is not included in the flower install
- Use WSL2
- Use Ubuntu 24.04 (not higher as pytorch version is 2.8 and not supported by python greater than 3.12)

## WSL2 on Windows with Flower
1. Setup
```shell
# If Ubuntu is not installed
wsl --install -d Ubuntu-24.04
# Otherwise select Ubuntu in terminal dropdown
wsl -d Ubuntu-24.04


# Install python and libs
sudo apt update
sudo apt install python3.12-venv python3-pip python3-dev

# Change to project directory
cd /mnt/c/dev_projects/flower_tutorial

# Create Virtual environment and install requirements 
python3 -m venv .flower-venv
source .flower-venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements-flower.txt

# Install flower requirements from pyproject.toml
python3 -m pip install -e .


# Test installation
python --version
pip freeze
dvc --version
flwr --version
nvidia-smi

# Initialize DVC
dvc init
# Set up remote location for DVC backup 
dvc remote add --local -d storage /mnt/d/dvcstore
```
2. Prepare a Dataset in DVC
```shell
create_dataset_version.sh <data file> <version>
```

3. Run Data pipeline in DVC (pre-process)
```shell
dvc exp run
```

4. Start a MLFlow server (another terminal)
```shell
mlflow server --host 0.0.0.0 --port 8100
```

5. Run a Flower round with ML
```shell
flwr run . --stream
```
