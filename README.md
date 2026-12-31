Predictive Modeling Using Machine Learning

Project Overview

This project uses Convolutional Neural Network (CNN) to classify images into two categories: Cats and Dogs.

The model is trained using TensorFlow and Keras to identify whether an input image belongs to the Cat or Dog class.

Objectives

- Build a CNN-based image classification model.
- Train the model using the Cats and Dogs dataset.
- Evaluate model performance.
- Predict the class of new images.

Dataset Description

The dataset contains two categories:

- Cat
- Dog

Image Size: 128 × 128 pixels

Batch Size: 32

Training Images: 19,963

Validation Images: 4,990

Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

CNN Model Architecture

The CNN model contains:

1. Input Layer
2. Convolutional Layer (32 filters)
3. Max Pooling Layer
4. Convolutional Layer (64 filters)
5. Max Pooling Layer
6. Flatten Layer
7. Dense Layer (128 neurons)
8. Output Layer (Sigmoid Activation)

Model Performance

Metric| Result
Training Accuracy| 96.25%
Validation Accuracy| 78.32%
Validation Loss| 0.7284
ROC AUC Score| 0.8621

Confusion Matrix

| Predicted Cat| Predicted Dog
Actual Cat| 1967| 474
Actual Dog| 608| 1941

Prediction

The trained CNN model was tested with sample Cat and Dog images and successfully produced image class predictions.

Project Files

- "Predictive_Modeling.ipynb" – Jupyter Notebook containing the implementation.
- "cat_dog_cnn_model.keras" – Saved trained CNN model.
- "dataset/" – Cat and Dog image folders.

Conclusion

This project demonstrates how Convolutional Neural Networks can be used for binary image classification. The model was trained, evaluated using performance metrics, and tested with sample images.