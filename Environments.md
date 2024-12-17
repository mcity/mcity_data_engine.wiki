The Mcity Data Engine is designed to run in three types of environments:

# Local Developer Machine

We run our tests on a developer machine with the following hardware specifications:

* GPU: NVIDIA RTX 4090 (24 GB)
* CPU: Intel i9-13900K
* RAM: 64 GB DDR5

The software specifications can be found in the [README](https://github.com/daniel-bogdoll/mcity_data_engine?tab=readme-ov-file#readme).

# University of Michigan Cluster

The clusters [Great Lakes](https://its.umich.edu/advanced-research-computing/high-performance-computing/great-lakes) and [Lighthouse](https://its.umich.edu/advanced-research-computing/high-performance-computing/lighthouse) are available for training and inference given UofM affiliation. The compatibility with the provided OS, python versions etc. is tested with every update of the requirements.txt in the [Lighthouse Build](https://github.com/daniel-bogdoll/mcity_data_engine/actions/workflows/lighthouse_build.yml) action.

# Weights and Biases Launch

Based on [WandB Launch](https://docs.wandb.ai/guides/launch/) runs can be executed in dedicated Docker containters per run. The [Dockerfile.wandb](https://github.com/daniel-bogdoll/mcity_data_engine/blob/main/Dockerfile.wandb) defines that environments.