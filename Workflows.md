This page gives an overview of the implemented [workflows](https://github.com/daniel-bogdoll/mcity_data_engine/tree/main/workflows) in the Mcity Data Engine.

# How to add a new workflow

In order to implement a new workflow, development should be performed on a new branch:

```
git checkout -b <workflow-name>
git push -u origin <workflow-name>
```

* The functionality of the workflow itself is implemented in a [workflows](https://github.com/mcity/mcity_data_engine/tree/main/workflows)/`<workflow-name>.py` file.
* All parameters will be in the [config/config.py](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py) file. Here, the `WORKFLOWS` dictionary should be extended with a `<workflow-name>` key.
* The [main](https://github.com/mcity/mcity_data_engine/blob/main/main.py) function needs to import the workflow. All calls of the functions implemented takes place in a new `def workflow_<workflow-name>():` function. This function is then added to the `execute(self)` function of the `WorkflowExecutor` class
* Tests for the new workflow should be implemented in a new [test](https://github.com/mcity/mcity_data_engine/tree/main/tests)/`workflow_<workflow-name>_test.py` file. Each test should 1) load a dataset in V51 format from Hugging Face, 2) prepare a run configuration, 3) run the workflow function imported form main.py, and 4) test the results based on fields stored in the V51 dataset.

Tests can locally be run with `pytest -s path/to/test_file.py::test_function_name`. They will automatically be called as part of the [Tests & Documentation workflow](https://github.com/mcity/mcity_data_engine/blob/main/.github/workflows/tests_documentation.yml) on GitHub for every Pull Request and push or merge to the main branch.

After finishing development and testing, rebase on main with `git rebase main` first. Then, a [Pull Request](https://github.com/mcity/mcity_data_engine/pulls) for the branch needs to be opened and merged, if all tests pass. Once merged int main, the workflow should be added to this Wiki.

# Workflows

The Data Engine is defined through several workflows for different tasks. There are workflows for tasks such as data download, sample selection, model training, manual labeling, or autolabeling.

## AWS Download

- [main.py - workflow_aws_download()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config. py - aws_download](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/aws_download](https://github.com/daniel-bogdoll/mcity_data_engine/blob/main/workflows/aws_download.py)
- [tests/workflow_aws_download_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_aws_download_test.py)
- [cloud](https://github.com/mcity/mcity_data_engine/tree/main/cloud)

The workflow `aws_download` is designed to download large amounts of data from an AWS S3 bucket. Since AWS configurations are highly specific, each user needs to implement their own workflow and provide their own set of parameters.

For Mcity data, we provide an exemplary implementation. First, the cloud folder shows an example of how to select data from multiple buckets, filtered by date and subsequently downsampled to a requested frequency. To run it, connect to an AWS EC2 instance (r5.2x large), clone the data engine repository, and run the following code in the ```mcity_data_engine/cloud``` folder:

```
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python main.py --start 2023-11-21 --end 2023-11-21 --rate 1
```

The `start`, `end`, and `rate` inputs are examples. This looks for data between the given range, downsamples it to the requested framerate, and brings it into a single S3 bucket. We define this AWS S3 bucket by `bucket` and `prefix` in the configuration. Since AWS data egress generates cost, the 'test_run' is set to `True` as a default safety measure. It needs to be set to `False` for an actual download. If more than one workflow are selected, the `selected_dataset_overwrite` parameter makes sure to use the just downloaded AWS dataset for further processing. After a successful download, the data is extracted following a V51 dataset format. This way the data can directly be loaded by Voxel51 without further processing.

## Anomaly Detection

- [main.py - workflow_anomaly_detection()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config.py - anomaly_detection](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/anomaly_detection](https://github.com/mcity/mcity_data_engine/blob/main/workflows/anomaly_detection.py)
- [tests/workflow_anomaly_detection_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_anomaly_detection_test.py)

The `anomaly_detection` workflow learns anomaly detection models based on a provided normality. The provided models are based on the [Anomalib library](https://github.com/openvinotoolkit/anomalib) and generate pixel-wise anomaly masks during inference. As the models are trained in a label-free fashion, for complex datasets it might be necessary to simplify the data distribution. We provide an exemplary pre-processing pipeline for the Fisheye8K dataset, where we only select data from a single camera. We identify `Truck` as a rare class and exclude all samples with Trucks from the training dataset. During inference, each sample is assigned a pixel-wise anomaly mask and a sample-wise anomaly score. In the mode `train`, as defined in the config, the workflow creates a dedicated new dataset for anomaly detection including necessary pre-processing performs inference and evaluation on the val subsplit. In the mode 'inference', a trained model is loaded and used for inference on the provided dataset directly.

## Embedding Selection

- [main.py - workflow_embedding_selection()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config.py - embedding_selection](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/workflow_embedding_selection](https://github.com/mcity/mcity_data_engine/blob/main/workflows/embedding_selection.py)
- [tests/workflow_embedding_selection_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_embedding_selection_test.py)

The workflow `embedding_selection` leverages pre-trained models fom the [Voxel51 Model Zoo](https://docs.voxel51.com/model_zoo/index.html) to generate embeddings. These embeddings are used to compute the relevance of those embeddings, primarily with the help of [Voxel51 Brain](https://docs.voxel51.com/brain.html) functions. The workflow detects both representative and rare embeddings first and then select similar samples to increase the total number of selected images. The workflow can be heavily parameterized to steer the size of the selected subset. An ensemble of embedding models is utilized, each selecting samples. Thus, each sample is also assigned a count how often it was selected by the different embedding models, describing its model-independant relevance.

## Ensemble Selection

- [main.py - workflow_ensemble_selection()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config.py - ensemble_selection](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/workflow_ensemble_selection](https://github.com/mcity/mcity_data_engine/blob/main/workflows/ensemble_selection.py)
- [tests/workflow_ensemble_selection_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_ensemble_selection_test.py)

The `ensemble_selection` workflow is designed to select samples based on the agreement of pre-trained object detection models. The default config field `pred_zsod_ ` signalizes that the workflow expects predictions of zero-shot object detection models. By changing this prefix, any object detections can be utilized. Based on a list of classes of interest, the workflow selects samples where multiple object detections agree on instances of the selected classes. This way, if a class only occurs rarely but can be detected by an existing object-detection model, these instances can be detected. Samples can also be filtered by the number of instances per sample.

## Auto Labeling

- [main.py - workflow_auto_labeling()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config.py - auto_labeling](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/workflow_auto_labeling](https://github.com/mcity/mcity_data_engine/blob/main/workflows/auto_labeling.py)
- [tests/workflow_auto_labeling_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_auto_labeling_test.py)
- [custom_models](https://github.com/mcity/mcity_data_engine/tree/main/custom_models)

The `auto_labeling` workflow is designed to train models and subsequently auto label samples during inference. The Data Engine primarily leverages models implemented in [Huggingface Transformers](https://github.com/huggingface/transformers) for training and inference. Supported object detection models can be found in the list of supported models for the [AutoModelForObjectDetection](https://huggingface.co/docs/transformers/v4.48.0/en/model_doc/auto#transformers.AutoModelForObjectDetection). All models listed in the [Vision Models](https://huggingface.co/docs/transformers/model_doc/conditional_detr) category which have a [_ForObjectDetection_](https://huggingface.co/docs/transformers/model_doc/conditional_detr#transformers.ConditionalDetrForObjectDetection) section can be utilized.

In addition, the Data Engine supports custom model implementations, which is especially relevant in a research context. To support old models, each custom models runs in its own container with either Docker or Singularity. We provide an exemplary integration of [Co-DETR](https://github.com/mcity/mcity_data_engine/tree/main/custom_models/CoDETR), a leading model in object detection. By forking the original repository, minor changes to connect it to the Data Engine are possible. In addition, the provided `Dockerfile` isolated the implementation properly.

## Auto Labeling Zero Shot

- [main.py - workflow_zero_shot_object_detection()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config.py - auto_labeling_zero_shot](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/workflow_auto_labeling](https://github.com/mcity/mcity_data_engine/blob/main/workflows/auto_labeling.py)
- [tests/workflow_zero_shot_od_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_zero_shot_od_test.py)

The `zero_shot_object_detection` workflow leverages pre-trained models from [HuggingFace](https://huggingface.co/docs/transformers/en/tasks/zero_shot_object_detection), supporting all [available architectures](https://huggingface.co/docs/transformers/main/en/model_doc/auto#transformers.AutoModelForZeroShotObjectDetection). Given a list of objects of interest, these models generate bounding boxes on images. As these models are slow, the Data Engine provides a multi-processing multi-GPU inference implementation to achieve high GPU utilization over multiple GPUs. 

## Manual Labeling

- [labeling](https://github.com/mcity/mcity_data_engine/blob/main/workflows/labeling.ipynb)

The manual `labeling` workflow leverages the results of the data selection workflows to select a subset of data that is of interest for labeling. This data is exported and can be either labeled manually or with one of the `Auto Labeling` workflows subsequently. Manual labeling can be performed with the [CVAT](https://www.cvat.ai/) tool.


## Class Mapping 

- [main.py - workflow_class_mapping()](https://github.com/mcity/mcity_data_engine/blob/main/main.py)
- [config.py - class_mapping](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/workflow_class_mapping](https://github.com/mcity/mcity_data_engine/blob/main/workflows/class_mapping.py)
- [tests/workflow_class_mapping_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_class_mapping_test.py)

The `class_mapping` workflow facilitates alignment of class labels between a source dataset and a more granular target dataset. By leveraging zero-shot image classification models from [HuggingFace](https://huggingface.co/docs/transformers/en/tasks/zero_shot_image_classification), it generates new tags on the detections of the source dataset that can be manually reviewed and adjusted to ensure proper labeling. The system efficiently handles one-to-one mappings where identical classes simply have different names across datasets. This streamlined workflow facilitates working with multiple datasets by easing data preprocessing and ensuring consistent class alignment. Additionally, the workflow supports [all available architectures](https://huggingface.co/docs/transformers/main/en/model_doc/auto#transformers.AutoModelForZeroShotImageClassification) for zero-shot image classification, enhancing flexibility and compatibility with various pre-trained models.

## Data Ingest 

- [config.py - data_ingest](https://github.com/mcity/mcity_data_engine/blob/main/config/config.py)
- [workflows/workflow_data_ingest](https://github.com/mcity/mcity_data_engine/blob/main/workflows/data_ingest.py)
- [tests/workflow_data_ingest_test](https://github.com/mcity/mcity_data_engine/blob/main/tests/workflow_data_ingest_test.py)

The `data_ingest` workflow streamlines the process of converting diverse dataset formats into a standardized FiftyOne dataset compatible with the Mcity Data Engine. It supports videos (MP4, MOV, AVI), raw image folders (JPG, JPEG, PNG), and annotation formats like COCO, YOLO, and CVAT-XML. With built-in format detection, users can directly ingest their data without manual configuration. For video files, the workflow allows users to specify a custom sampling rate (frames per second), making it easy to control dataset size and granularity. The ingested dataset is immediately ready for downstream processing within the Mcity Data Engine pipeline.