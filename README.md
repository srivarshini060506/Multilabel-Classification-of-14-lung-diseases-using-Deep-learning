# Multi-Label Classification of Lung Diseases using Deep Learning

## Project Overview
This project focuses on predicting multiple lung diseases from chest X-ray images using deep learning. The NIH ChestX-ray14 dataset is used, which contains 14 disease labels.

Initially, we worked on pneumonia detection using binary classification. Later, the project was extended to multi-label classification, where a single X-ray image can have multiple diseases.

## Objectives
- Detect 14 lung diseases from chest X-ray images
- Handle multi-label classification problem
- Compare performance of different deep learning models
- Improve results using ensemble methods

## Dataset
- Dataset: NIH ChestX-ray14 (Kaggle)
- Total images: 112000+
- Number of classes: 14
- Each image may contain multiple labels

## Models Used

### Multi-Label Classification
- EfficientNetB0
- MobileNetV2

## Methodology
1. Data preprocessing and label creation
2. Train, validation, and test split
3. Handling class imbalance
4. Model training using transfer learning
5. Fine-tuning of models
6. Ensemble of EfficientNetB0 and MobileNetV2
7. Calibration using temperature scaling
8. Thresholding to get final predictions

## Results
- MobileNetV2 AUC: 0.75
- EfficientNetB0 AUC: 0.76
- Ensemble Model AUC: 0.788

The ensemble model gave better performance compared to individual models.

## Key Observations
- Ensemble method improved overall performance
- Some diseases have lower accuracy due to fewer samples
- Multi-label classification is more complex than binary classification

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib

## Future Work
- Improve performance using better ensemble methods
- Try transformer-based models
- Improve results for less frequent diseases

## Team Members
- Srivarshini
- Swarna
- Maneesha
- Kanaka Mahalakshmi

## Note
This project was done as part of academic work to understand deep learning techniques for medical image analysis.
