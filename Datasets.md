This page gives an overview of the available [datasets](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) in the Mcity Data Engine. The Mcity Data Engine uses [fiftyone](https://github.com/voxel51/fiftyone) by Voxel51 internally to represent datasets. This means that any dataset, once imported, can be used with the Data Engine.

All necessary information to load a dataset are stored in [config/datasets.yaml](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) and used by [utils/dataset_loader.py](https://github.com/mcity/mcity_data_engine/blob/main/utils/dataset_loader.py) to load the dataset.

# How to add a new dataset


# Hugging Face Integration

To upload datasets to Hugging Face with Voxel51, load private datasets from Hugging Face, and run the tests successfully, you need to set a [Hugging Face token](https://huggingface.co/docs/hub/en/security-tokens):

Locally: Create a ```.secrets``` file in the root folder with the following content:
```
HF_TOKEN=<YOUR_HF_TOKEN>
```

GitHub: Create a [secret in Github Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) with the same name and content as above.

# Datasets

## Mcity Fisheye 2000 (labeled)

This dataset is currently only available internally at Mcity. Download the data with
```
cd datasets
scp -r <uniqname>@lighthouse.arc-ts.umich.edu:/nfs/turbo/coe-mcity/tinghanw/midadvrb_2000 .
```

If ```images/val``` contains json files, delete them.

## Mcity Fisheye 2100 (labeled)

An extended version of the Mcity Fisheye 2000 dataset that includes 100 additional frames where only vulnerable road users (VRU) were labeled.

This dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/dbogdoll/datasets/midadvrb_2100
```

## Mcity Fisheye 3-Months (unlabeled)

This dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/tinghanw/midadv_swinl_label_veh_0p3_ped_0p3_2023q4_yolov8_format_v2
```

## Mcity Fisheye Rolling (unlabeled)

This Mcity dataset can be generated on a rolling basis based on the provided [AWS download code](https://github.com/mcity/mcity_data_engine/tree/main/cloud). It creates an AWS S3 bucket with all the available data between two dates, downsampled to a requested framerate. Based on the `aws_download` workflow, this data can be downloaded locally, extracted, and made available as a Voxel51 dataset.

This dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/dbogdoll/datasets/dataengine_rolling/<requestes-framerate>
```

As part of the `aws_download` workflow, the dataset naming scheme is

```
now = datetime.datetime.now()
datetime_str = now.strftime("%Y-%m-%d_%H-%M-%S")
dataset_name = f"annarbor_rolling_{datetime_str}"
```

Thus, to load the dataset as part of a workflow, the name in the [datasets.yaml](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) needs to be changed accordingly. 

## Mcity Fisheye Anomalies: Pedestrians
This dataset is based on the ```Mcity Fisheye 2000 (labeled)``` dataset. It computes the splits newly with a ```train``` split that does not contain any pedestrians, and a ```val``` split which has pedestrians on every frame. This way, pedestrians can be treated as anomalies. It was first designed to evaluate the Anomalib library.

This dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/dbogdoll/datasets/ano_ped
```

## Fisheye 8k

This public dataset is provided on Huggingface in the Voxel51 format under [Voxel51/fisheye8k](https://huggingface.co/datasets/Voxel51/fisheye8k). All necessary downloading is performed within the Data Engine itself.


## MARS
Make sure you have entered your [SSH key at Hugging Face](https://huggingface.co/settings/keys). Download the [MARS](https://ai4ce.github.io/MARS/) dataset with

```
sudo apt-get install git-lfs
git lfs install
git clone git@hf.co:datasets/ai4ce/MARS
```
