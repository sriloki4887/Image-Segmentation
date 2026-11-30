# Image-Segmentation
Semantic image segmentation using PyTorch, comparing U-Net and DeepLabV3 (ResNet-50) to detect and segment Person, Car, Chair, and Clock. Includes data preprocessing, model training, evaluation using IoU and Dice Score, and prediction visualisations.
# Semantic Image Segmentation Using Deep Learning

## Project Overview

This project focuses on semantic image segmentation using deep learning techniques. It implements and compares two models, **U-Net** and **DeepLabV3 with a ResNet-50 backbone**, to identify and segment four object categories:

- Person
- Car
- Chair
- Clock

Background is included as a fifth class. The project uses PyTorch to train and evaluate both models.

## Objectives

- Explore and preprocess an image annotation dataset.
- Generate semantic segmentation masks from object annotations.
- Implement U-Net and DeepLabV3 models.
- Train and evaluate both models.
- Compare their performance using segmentation metrics.
- Visualise predictions on test images and AI-generated images.

## Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Dataset and Preprocessing

- Total images: 700
- Training images: 490
- Validation images: 105
- Testing images: 105
- Image size: 256 × 256
- Segmentation classes: 5 (Background, Person, Car, Chair and Clock)

Polygon and Run-Length Encoding (RLE) annotations were converted into semantic segmentation masks. Images and masks were resized to 256 × 256 pixels.

## Models Implemented

### 1. U-Net
A convolutional neural network designed for image segmentation. It uses an encoder-decoder architecture with skip connections to capture image details.

### 2. DeepLabV3 (ResNet-50)
A pretrained segmentation model using a ResNet-50 backbone to extract image features and identify object regions.

## Model Performance

The models were evaluated using Mean Intersection over Union (Mean IoU) and Mean Dice Score.

| Metric | U-Net | DeepLabV3 |
|---|---:|---:|
| Mean IoU | 0.1463 | 0.1038 |
| Mean Dice | 0.2051 | 0.1682 |

**Key Finding:** U-Net achieved better overall Mean IoU and Mean Dice scores than DeepLabV3 in this experiment.

Both models struggled to identify some smaller object classes, particularly cars and clocks. This may be related to class imbalance and the limited number of training images.

## Visual Results

The project includes:
- Original images and their segmentation masks.
- Model prediction comparisons.
- Class distribution visualisations.
- Predictions on 10 AI-generated test images.

The AI-generated image results are qualitative comparisons because ground-truth masks were not available.

## Evaluation Metrics

- Pixel Accuracy
- Intersection over Union (IoU)
- Dice Score
- Mean IoU
- Mean Dice Score

## How to Run the Project

1. Open the project notebook in Google Colab.
2. Upload or connect the required dataset.
3. Install the required Python libraries.
4. Run the notebook cells in order.
5. Train the U-Net and DeepLabV3 models.
6. Evaluate the models and view the prediction results.

## Key Learning Outcomes

- Understanding semantic image segmentation.
- Working with image annotations and segmentation masks.
- Implementing deep learning models using PyTorch.
- Training and evaluating computer vision models.
- Comparing model performance using evaluation metrics.
- Visualising image segmentation predictions.

