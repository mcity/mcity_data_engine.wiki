The Mcity Data Engine is designed to run in three types of environments:

# Local Developer Machine

We run our tests on a developer machine with the following hardware specifications:

* GPU: 1 x NVIDIA RTX 4090 (24 GB)
* CPU: Intel i9-13900K (32 core)
* RAM: 64 GB

The software specifications can be found in the [README](https://github.com/mcity/mcity_data_engine?tab=readme-ov-file#readme).

# University of Michigan Cluster

The clusters [Great Lakes](https://its.umich.edu/advanced-research-computing/high-performance-computing/great-lakes) and [Lighthouse](https://its.umich.edu/advanced-research-computing/high-performance-computing/lighthouse) are available for training and inference given UofM affiliation. The compatibility with the provided OS, python versions etc. is tested with every update of the requirements.txt in the [Lighthouse Build](https://github.com/mcity/mcity_data_engine/actions/workflows/lighthouse_build.yml) action.

We run the Data Engine on the following hardware specifications:

* GPU: 8 x NVIDIA H 100 (80 GB)
* CPU: Intel Xeon Gold 6448Y (64 core)
* RAM: 128 GB

To use an interactive VS Code session, follow this [Lighthouse Visual Studio Code](https://documentation.its.umich.edu/arc-hpc/open-ondemand/vs-code) tutorial and setup `python/3.11.5`.



# Weights and Biases Launch

> **Weights and Biases Launch is deprecated**. As an expected [support of SLURM](https://community.wandb.ai/t/slurm-and-launch-agent/6803/4) does not seem to be implemented anytime soon, it was decided to remove the integration from the main branch. If you are interested in how to use WandB Launch, take a look at the [wandb-launch](https://github.com/mcity/mcity_data_engine/tree/wandb-launch) branch.

Based on [WandB Launch](https://docs.wandb.ai/guides/launch/) runs can be executed in dedicated Docker containters per run. The [Dockerfile.wandb](https://github.com/mcity/mcity_data_engine/blob/main/Dockerfile.wandb) defines that environment.

To fill queues with your local machine, you need to setup an [agent](https://docs.wandb.ai/guides/launch/setup-launch-docker):
```
wandb launch-agent -q <queue-name> --max-jobs <n>
```
In order to execute jobs on your own machine, the [following tools](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/pytorch) need to be installed:

- [Docker](https://docs.docker.com/engine/install/ubuntu/) incl. [post-installation](https://docs.docker.com/engine/install/linux-postinstall/)
- [CUDA](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#ubuntu)
- [Nvidia Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- [GitHub Authentication Caching](https://docs.github.com/en/get-started/getting-started-with-git/caching-your-github-credentials-in-git) with SSH

To launch a job on your machine with Docker, an [active agent](https://wandb.ai/mcity/launch/UnVuUXVldWU6NDQ0OTE4MA==/agents) needs to be running in a terminal. Adapt the [config](https://wandb.ai/mcity/launch/UnVuUXVldWU6NDQ0OTE4MA==/config) as necessary. Then, run

```
wandb launch --uri "git@github.com:mcity/mcity_data_engine.git" --job-name <name-run> --project mcity-data-engine --entry-point "python main.py" --dockerfile Dockerfile.wandb --queue data-engine
```

Locally, you will need to clean up old docker images once in a while. Run ```docker image prune --all --filter until=48h``` to delete docker images older than 48 hours.