# Tea Leaf Disease Detection and Classification using U-Net and VGG19

## Overview
This project implements an automated deep learning system for detecting and classifying diseases in tea leaves. The pipeline combines semantic segmentation and image classification to accurately identify diseased regions and determine the disease type.

The system first segments the tea leaf from the background using a U-Net architecture and then classifies the disease using a fine-tuned VGG19 convolutional neural network.

## Features
- Tea leaf segmentation using U-Net
- Disease classification using transfer learning (VGG19)
- Data preprocessing and augmentation
- Model training and evaluation
- Visualization of predictions

## Project Pipeline
1. Image preprocessing
2. Leaf segmentation using U-Net
3. Extraction of segmented leaf region
4. Disease classification using VGG19
5. Evaluation and visualization

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- PIL

## Installation
1. Clone the repository

```
git clone https://github.com/KrystalOpmeer/Plant-Disease-detection-and-classification-using-U-Net-and-VGG19.git
```

2. Navigate to the project directory

```
cd Plant-Disease-detection-and-classification-using-U-Net-and-VGG19
```

3. Install dependencies

```
pip install -r requirements.txt
```

## Usage
Run the notebook to train or evaluate the model:

```
App.ipynb
```

The notebook includes:
- Data preprocessing
- Model training
- Evaluation metrics
- Visualization of results

## Evaluation Metrics
The model performance is evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Applications
- Precision agriculture
- Early plant disease detection
- Smart farming systems
- Crop monitoring and management

## Future Improvements
- Deploy as a web application
- Real-time disease detection
- Mobile-based plant disease diagnosis
- Support for additional crop diseases

## License
This project is open-source and available for research and educational purposes.

## Author
Sooryan K R
Integrated M.Tech CSE
VIT Vellore
