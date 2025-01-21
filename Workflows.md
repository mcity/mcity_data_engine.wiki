This page gives an overview of the implemented [workflows](https://github.com/daniel-bogdoll/mcity_data_engine/tree/main/workflows) in the Mcity Data Engine.

# Rolling AWS Downloads

The workflow [aws_download](https://github.com/daniel-bogdoll/mcity_data_engine/blob/main/workflows/aws_download.py) downloads large amounts of data between two dates from an AWS S3 bucket in a rolling fashion.

# Data Selection: Unique and Representative Samples

Frame-wise analysis of data with Voxel51

# Data Selection: Pixel-wise Anomaly Detection

Pixel-wise anomaly detection with anomalib  

# Teacher Training

Training teacher model with labeled data. The Data Engine leverages models implemented in [Huggingface Transformers](https://github.com/huggingface/transformers) for training and inference. Supported object detection models can be found in the list of supported models for the [AutoModelForObjectDetection](https://huggingface.co/docs/transformers/v4.48.0/en/model_doc/auto#transformers.AutoModelForObjectDetection). All models listed in the [Vision Models](https://huggingface.co/docs/transformers/model_doc/conditional_detr) category which have a [_ForObjectDetection_](https://huggingface.co/docs/transformers/model_doc/conditional_detr#transformers.ConditionalDetrForObjectDetection) section can be utilized. 

# Zero Shot Teacher Inference

# Data Selection: Ensemble Exploration
