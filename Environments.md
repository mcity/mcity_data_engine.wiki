The Mcity Data Engine is designed to run in 3 types of environments:

# Local Developer Machine

We run our tests on a developer machine with the following hardware specifications:

* RTX 4090
* 64 GB of RAM

The software specifications can be found in the [README](https://github.com/daniel-bogdoll/mcity_data_engine?tab=readme-ov-file#readme).

# University of Michigan Cluster

The clusters [Great Lakes](https://its.umich.edu/advanced-research-computing/high-performance-computing/great-lakes) and [Lighthouse](https://its.umich.edu/advanced-research-computing/high-performance-computing/lighthouse) are available for training and inference given UofM affiliation. The compatibility with the provided OS, python versions etc. is tested with every update of the requirements.txt in the [Lighthouse Build](https://github.com/daniel-bogdoll/mcity_data_engine/actions/workflows/lighthouse_build.yml) action.

# Weights and Biases Docker Runs

Based on [WandB Launch](https://docs.wandb.ai/guides/launch/) runs can be executed in dedicated Docker containters per run. The [Dockerfile.wandb](https://github.com/daniel-bogdoll/mcity_data_engine/blob/main/Dockerfile.wandb) defines that environments.