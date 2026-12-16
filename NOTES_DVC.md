# Notes for DVC

## Version control of DICOM Datasets as a Manifest file

**Example File: data/manifests/series.csv**

- Contains Series UID and other IDs of required DICOM series
- This file is stored with DVC and versioned with Git (*.dvc)
- In an FL Round at each site node, it should be generated as part of the download scripts
    - In this example, it is generated from scripts/00_convert.py from a JSON file from a local Orthanc server
- A data pipeline for pre-processing should then read this manifest file and download the required DICOM series by UID.  This provides reproducibility.

### Setting up the DVC config

1. Set a remote data store for backup purposes
    - Include `--local` to prevent this from being added to git (`config.local`)
2. Apply autostage which will also run a `git add` when `dvc add` is run

```shell
# Example file path but can also use servers
dvc remote add --local -d storage <PATH TO STORAGE FOLDER> 
dvc config core.autostage true
```

### Versioning of Dataset
Every time the manifest file changes (and is stable), run these steps to capture the version and backup. 

```shell
# Add data file to DVC, this creates or updates the associated *.dvc
dvc add <PATH TO MANIFEST FILE>
# Add the *.dvc file to git and version it
git add <PATH TO MANIFEST FILE>.dvc <DIRECTORY OF MANIFEST FILE>/.gitignore
git commit -m "Series Data Manifest added"
git tag -a 'v1' -m 'Dataset v1'

# Push to remote DVC as backup of the Manifest file
dvc push

# Push to remote Git repo with tags
git push --follow-tags
```
OR 
```shell
# Run this script which will automate the steps (linux): 

create_dataset_version.sh <PATH TO MANIFEST FILE> [VERSION]
```

### Recalling a Dataset version
To reproduce a round with a specific dataset version, use git to restore the file. This reinstates the correct version of the `series.csv.dvc` which will be used by DVC to pull the corresponding manifest file (`series.csv`).

**Important** Always remember to run both `dvc add <file>` and `dvc push` 


```shell
# 1. View the commits
git log
# or view the tags
git tag
# or view a specific file - in this case the DVC metadata
git log --oneline -- data/manifests/series.csv.dvc
# 2. Select required version from Git
# Whole branch
git checkout <commit-id>
# Just the dataset
git restore --source=e4f5g6h -- data/manifests/series.csv.dvc
git restore --source=v1 -- data/manifests/series.csv.dvc
# 3. Restore dataset from DVC 
dvc pull data/manifests/series.csv.dvc
# sync data after a git checkout
dvc checkout
```

### Using Git Worktrees to separate whole versions
A Git Worktree creates a separate directory for the specified version allowing other code to remain as it is. 

```shell
git worktree add --detach ../round-001 round-001
cd ../round-001
dvc pull

# After use it can be deleted
git worktree remove ../round-001
```

### Summary
| Purpose | Recommended approach |
|---------|----------------------|
| Reproduce a previous FL round | `git switch --detach <tag>` followed by `dvc pull` |
| Compare datasets between rounds | `dvc diff <tag1> <tag2>` |
| Retrieve an earlier dataset only | `git restore --source=<tag> -- <file>.dvc` followed by `dvc pull <file>.dvc` |
| Run previous and current versions side by side | `git worktree add --detach ../<tag> <tag>` followed by `dvc pull` in the new worktree |


## Running a data pipeline with DVC
Some of the pre-processing of the data can be run as a DVC pipeline (`experiment`). This requires two files:
- `dvc.yaml`  
- `params.yaml`

```shell
dvc run exp
```

Once run, `dvc.lock` preserves the versions.

| File | Purpose | Commit to Git? |
|------|---------|----------------|
| `dvc.yaml` | Defines pipeline stages, commands, dependencies and outputs | Yes |
| `dvc.lock` | Records the exact dependency and output hashes for the pipeline execution | Yes |
| `params.yaml` | Defines the parameters used by the pipeline | Yes |

```shell
git add dvc.yaml dvc.lock params.yaml
git commit -m "Record FL training round 001"
git tag round-001
git push --folllow-tags
```

### 1. Retrieval of DICOM data
- The manifest file is used by scripts/01_retrieve.py to download the DICOM zip files into `data/dicom/raw`

## 2. Pre-processing of Raw data
- Unzips downloaded data in `raw` and extracts them into `processed`

*Other processing stages can be added as required*


