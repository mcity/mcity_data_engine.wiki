This page gives an overview of the available [datasets](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) in the Mcity Data Engine. The Mcity Data Engine uses [fiftyone](https://github.com/voxel51/fiftyone) by Voxel51 internally to represent datasets. This means that any dataset, once imported, can be used with the Data Engine. All necessary information to load a dataset are stored in [config/datasets.yaml](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) and used by [utils/dataset_loader.py](https://github.com/mcity/mcity_data_engine/blob/main/utils/dataset_loader.py) to load the dataset. Using a dataset with the engine is done by choosing a name from [datasets.yaml](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) and setting it as the `SELECTED_DATASET` variable in the [config.py](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py).

If a dataset comes with labels, the Data Engine expects them in the field `ground_truth`. Splits should be defined by sample tags `train`, `val`, or `test`. For training, the Data Engine expects all three splits to be present. We perform some [automatic post-processing](https://github.com/mcity/mcity_data_engine/blob/main/utils/dataset_loader.py) on datasets to help with slight deviations from these expectations. Voxel51 bounding boxes are defined in the format `top_left_x, top_left_y, w, h` in rel. coordinates between 0 and 1.

# Torch Integration
The Mcity Data Engine provides an efficient conversion [from a Voxel51 dataset to a Torch dataset](https://github.com/mcity/mcity_data_engine/blob/main/utils/data_loader.py) for training and dataset iterations. Torch datasets follow the COCO format with bounding boxes in `top_left_x, top_left_y, w, h` in absolute pixel coordinates.

# Hugging Face Integration

The Mcity Data Engine provides a conversion [from a Torch dataset to a Hugging Face dataset](https://github.com/mcity/mcity_data_engine/blob/main/utils/data_loader.py) for training and efficient dataset iterations. Hugging Face datasets follow the COCO format with bounding boxes in `top_left_x, top_left_y, w, h` in absolute pixel coordinates.

To upload datasets to Hugging Face with Voxel51, load private datasets from Hugging Face, and run the tests successfully, you need to set a [Hugging Face token](https://huggingface.co/docs/hub/en/security-tokens). For local usage, create a ```.secrets``` file in the root folder with the following content:
```
HF_TOKEN=<YOUR_HF_TOKEN>
```

To support private datasets during GitHub Actions, create a [secret in Github Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) with the same name and content as above.

# How to add a new dataset

* The dataset needs to be available locally or on [Huggingface in the Voxel51 format](https://docs.voxel51.com/integrations/huggingface.html#loading-datasets-from-the-hub)
* The [config/datasets.yaml](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) file needs to be extended by an entry. Necessary fields are `name` and `load_fct`, and either `local_path` to load a dataset from disk or `hf_dataset_name` to load it from Huggingface.
* In [utils/dataset_loader.py](https://github.com/mcity/mcity_data_engine/blob/main/utils/dataset_loader.py), a function with the same name as defined by `load_fct` needs to be implemented to load and return the dataset.

# Datasets

## Public Datasets

### FishEye8K

![image](https://github.com/user-attachments/assets/f85c600b-d487-41ff-b43a-c3d2125bb1e6)

The public Fisheye8K dataset consists of 8,000 annotated images with 157K bounding boxes of five object classes. The `Voxel51/fisheye8k` version is provided on Hugging Face in the Voxel51 format under [Voxel51/fisheye8k](https://huggingface.co/datasets/Voxel51/fisheye8k). All necessary downloading is performed within the Data Engine itself.

### SUN RGB-D

![teaser](https://github.com/user-attachments/assets/d49f8d86-480c-4a09-aeae-584eb78f49c0)

The 'SUN RGB-D' public dataset is supported for local loading. After [downloading it manually](https://rgbd.cs.princeton.edu/), the `local_path` in the [datasets.yaml](https://github.com/mcity/mcity_data_engine/blob/main/config/datasets.yaml) needs to be set accordingly. It contains 10,335 RGB-D images, each of which has a corresponding RGB image, depth image, and camera intrinsics.

### Open MARS

![image](https://github.com/user-attachments/assets/44e117b9-4b94-47ef-9744-6f4951fa635f)

> ⚠️ The loading functions for MARS in [utils/dataset_loader.py](https://github.com/mcity/mcity_data_engine/blob/main/utils/dataset_loader.py) are not yet fully implemented. However, as MARS follows the NuScenes format, the pip environment includes a custom [nuscenes-devkit](https://github.com/mcity/mcity_data_engine/blob/main/requirements.txt) compatible with the other packages, so the environment is prepared to load the dataset. Details on how to load a Nuscenes dataset with Voxel51 can be found in their [Blog](https://voxel51.com/blog/nuscenes-dataset-navigating-the-road-ahead/).

The [Open Mars Dataset](https://ai4ce.github.io/MARS/) is a multimodal autonomous vehicle dataset recorded in Ann Arbor. It consists of the parts `mars_multitraversal` and `mars_multiagent`.

To download it, make sure you have entered your [SSH key at Hugging Face](https://huggingface.co/settings/keys). Download the [MARS](https://ai4ce.github.io/MARS/) dataset with

```
sudo apt-get install git-lfs
git lfs install
git clone git@hf.co:datasets/ai4ce/MARS
```

## Mcity Datasets

### Mcity Fisheye 2000 (labeled)

The `mcity_fisheye_2000` dataset is currently only available internally at Mcity. Download the data with
```
cd datasets
scp -r <uniqname>@lighthouse.arc-ts.umich.edu:/nfs/turbo/coe-mcity/tinghanw/midadvrb_2000 .
```

If ```images/val``` contains json files, delete them.

### Mcity Fisheye 2100 VRU (labeled)

The `mcity_fisheye_2100_vru` dataset is an extended version of the Mcity Fisheye 2000 dataset that includes 100 additional frames where only vulnerable road users (VRU) were labeled.

This dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/dbogdoll/datasets/midadvrb_2100
```

### Mcity Fisheye 3-Months (unlabeled)

The `mcity_fisheye_3_months` is a small selection of frames within a time period of 3 months. dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/tinghanw/midadv_swinl_label_veh_0p3_ped_0p3_2023q4_yolov8_format_v2
```

### Mcity Fisheye Rolling (unlabeled)

The `annarbor_rolling` Mcity dataset can be generated on a rolling basis based on the provided [AWS download code](https://github.com/mcity/mcity_data_engine/tree/main/cloud). It creates an AWS S3 bucket with all the available data between two dates, downsampled to a requested framerate. Based on the `aws_download` workflow, this data can be downloaded locally, extracted, and made available as a Voxel51 dataset.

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

### Mcity Fisheye Anomalies: Pedestrians
The `mcity_fisheye_ano_ped` dataset is based on the ```Mcity Fisheye 2000 (labeled)``` dataset. It computes the splits newly with a ```train``` split that does not contain any pedestrians, and a ```val``` split which has pedestrians on every frame. This way, pedestrians can be treated as anomalies. It was first designed to evaluate the Anomalib library.

This dataset is currently only available internally at Mcity. It is located at 
```
/nfs/turbo/coe-mcity/dbogdoll/datasets/ano_ped
```