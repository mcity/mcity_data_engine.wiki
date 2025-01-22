This page gives an overview of the implemented [workflows](https://github.com/daniel-bogdoll/mcity_data_engine/tree/main/workflows) in the Mcity Data Engine.

# Rolling AWS Downloads

The workflow [aws_download](https://github.com/daniel-bogdoll/mcity_data_engine/blob/main/workflows/aws_download.py) downloads large amounts of data between two dates from an AWS S3 bucket in a rolling fashion.

In the context of Mcity data, you first need to connect to an AWS EC2 instance (r5.2x large) , clone the data engine repository there, and run the following code in the ```mcity_data_engine/cloud``` folder:

```
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python main.py --start 2023-11-21 --end 2023-11-21 --rate 1
```

The start, end, and rate inputs are examples here. This looks for data between the given range, downsamples it to the requested framerate, and brings it into a S3 bucket, from where we can download and extract it locally with the data engine.

# Data Selection: Unique and Representative Samples

Frame-wise analysis of data with Voxel51

# Data Selection: Pixel-wise Anomaly Detection

Pixel-wise anomaly detection with anomalib  

# Teacher Training

Training teacher model with labeled data. The Data Engine leverages models implemented in [Huggingface Transformers](https://github.com/huggingface/transformers) for training and inference. Supported object detection models can be found in the list of supported models for the [AutoModelForObjectDetection](https://huggingface.co/docs/transformers/v4.48.0/en/model_doc/auto#transformers.AutoModelForObjectDetection). All models listed in the [Vision Models](https://huggingface.co/docs/transformers/model_doc/conditional_detr) category which have a [_ForObjectDetection_](https://huggingface.co/docs/transformers/model_doc/conditional_detr#transformers.ConditionalDetrForObjectDetection) section can be utilized. 

# Zero Shot Teacher Inference

# Data Selection: Ensemble Exploration
