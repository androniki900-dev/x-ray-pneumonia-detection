# X-Ray Pneumonia Detection

In this project I tried to build a model that can classify chest X-ray images as either normal or pneumonia.

 # Description

The main goal was to work with medical images and perform binary classification:
- Normal
- Pneumonia

I started with data preprocessing and cleaning, and then trained deep learning models to solve the problem.

# What I did

More specifically:
- Cleaned the dataset (removed blurry images)
- Resized and normalized images
- Cropped the images to focus more on the lung area
- Converted images to grayscale where needed

I also did some analysis:
- Used PCA to check if the classes are easily separable
- Calculated mean images for each class (normal vs pneumonia)
- Explored the dataset to better understand it

# Models

I tried two approaches:

## 1. Custom CNN
- Convolutional layers + pooling
- Dropout for regularization
- Sigmoid output for binary classification

### 2. MobileNetV2 (transfer learning)
- Used a pretrained model (ImageNet)
- Faster training
- Good performance overall

#  Results

- Accuracy around 96–97%
- The model performs well in detecting pneumonia cases
- There was some class imbalance, handled using class weights

# Tools & Libraries

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

# Files

- `x-rays_project_finished.html`: full notebook exported as HTML

# Notes

From the PCA results, it seems that the classes are not clearly separable, so the problem is not very easy.

Even so, both models achieved good performance.


# Androniki Metaxa # 
