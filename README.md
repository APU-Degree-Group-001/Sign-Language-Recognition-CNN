# Sign Language Recognition using CNN

## Overview

This project is adapted from the original implementation by [kaushikrohit004](https://github.com/kaushikrohit004/Sign-Language-Recognition-using-CNN).

The original project implements American Sign Language (ASL) alphabet recognition using a Convolutional Neural Network (CNN). It processes hand gesture images and classifies them into their corresponding alphabet characters.

The original implementation was used as the foundation for this project, with modifications and additional implementations introduced to improve dataset management, model storage, hyperparameter experimentation and performance evaluation.

## Modifications and Improvements

The following modifications and additional implementations were made:

1. **Dataset Download and Caching:** Modified the dataset loading process to download the ASL dataset from Kaggle. Preprocessed image data and corresponding labels are stored in `.npy` files to avoid repeatedly processing the dataset.

2. **Training History Storage:** Implemented functionality to save and reload training history using pickle files. This allows training and validation accuracy and loss to be retrieved for further analysis without retraining the models.

3. **Model Storage and Reusability:** Extended the model-saving implementation to save individual trained models in `.keras` format and reload existing models when available.

4. **Learning Rate Experimentation:** Introduced experiments to investigate how different learning rates affect CNN model performance.

5. **Batch Size Experimentation:** Introduced experiments using different batch sizes (16, 32 and 64) to compare their effects on model training and performance.

6. **Performance Evaluation:** Added test-set evaluation and performance comparisons using training accuracy, validation accuracy, test accuracy and loss. Additional evaluation metrics include weighted precision, weighted recall, weighted F1-score and a confusion matrix.

7. **Webcam Recognition:** Retained and adapted the OpenCV-based webcam recognition functionality to recognise ASL alphabet gestures in real time.

## Project Objective

The objective of this modified implementation is to investigate how different hyperparameters and model architectures affect the performance of CNN-based American Sign Language recognition.

The experiments focus on comparing learning rates and batch sizes, evaluating model performance and exploring the use of transfer learning.

## Original Repository

This project is adapted from:

- **Repository:** [Sign Language Recognition using CNN](https://github.com/kaushikrohit004/Sign-Language-Recognition-using-CNN)
- **Original Author:** kaushikrohit004

The original implementation is acknowledged, and modifications and additional implementations have been made for experimentation, dataset management, model evaluation and performance analysis.
