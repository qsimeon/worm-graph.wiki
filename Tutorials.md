# Tutorials 

Find examples of using our computational platform in this section!

## Pipeline Structure

### Overview
The pipeline is designed to be modular, adaptable to various use cases, and geared to handle multiple experimental trials, utilizing the Hydra Library from Meta.

### Configuration Management
Modify the configuration files (`*.yaml`) inside the "configs" folder to configure the pipeline. It contains three crucial components:

1. **submodule folder:** Holds the configuration files for each individual submodule.
2. **experiment folder:** Stores the configuration files of experiments.
3. **`pipeline.yaml` configuration file:** The main configuration file.

The only changes allowed in `pipeline.yaml` configuration file are:
- When using the pipeline locally, change `defaults.override hydra/launcher` to `submitit_local` and delete the `launcher` configuration inside `hydra`.
- When using the pipeline in a computational cluster, change `defaults.override hydra/launcher` to `submitit_cluster` and keep the `launcher` configuration inside `hydra`.

#### Logs Folder
A new folder, named using the `yyyy_MM_dd_HH_mm_ss` format, will be created inside `logs/hydra` during each pipeline run, storing all submodules relevant information for future analysis.

#### Submodule vs Experiment Configuration File
- **Submodule Configuration File:** Manages a single, independent submodule configuration.
- **Experiment Configuration File:** Specifies configurations for a set of submodules, and can launch multiple values for various configuration parameters.

## Running the Pipeline

### Running a Single Submodule
1. Navigate to `configs/submodule/your_submodule` and adjust parameters as you desire.
2. Execute in your terminal `python main.py +submodule=your_submodule`.

_Example:_ 
```bash
python main.py +submodule=model
```

### Running a Set of Submodules
1. Navigate to `configs/submodule` and modify submodule files you want to use.
2. Execute in your terminal `python main.py +submodule=[submodule1,submodule2,…]`.

**Note:** Ensure no spaces between submodule names to prevent errors.

_Example:_ 
```bash
python main.py +submodule=[dataset,model,train,visualize]
```

## Running an Experiment

### Basic Experiment Template

```yaml
# @package _global_
defaults:
  - override /submodule: [submodule1, submodule2, ...]
  - _self_

submodule:
  dataset:
    num_worms: all
    k_splits: 2
    ...
  model:
    type: NetworkLSTM
    input_size: 302
    ...
  train:
    optimizer: AdamW
    lr: 0.001
    ...

hydra:
  mode: MULTIRUN

experiment:
  name: my_experiment
  seed: 42
```
1. **defaults:** Declare all submodules used in the experiment.
2. **submodule:** Specify **all** parameters of the selected submodules.
3. **hydra:** Manage multiple trials of the same experiment.
4. **experiment:** Define the name and seed for the experiment.

_Example:_ Suppose you have filled this template inside `my_experiment.yaml`
```bash
python main.py +experiment=my_experiment
```

### Testing Multiple Parameters

You can test various parameter values in a single experiment run with Hydra's power by adding the `sweeper` property to the `hydra` header:

```yaml
hydra:
  mode: MULTIRUN
  sweeper:
      params:
        submodule.dataset.num_named_neurons: 10, 20, 30
        submodule.model.type: NetworkLSTM, NeuralTransformer
```
In this example, Hydra will launch the experiment six times, scanning all possible combinations of the specified model types and named neurons in the datasets while maintaining other parameters constant.