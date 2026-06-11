# Flower Classification using Convolutional Neural Networks (CNN)

## Project Overview

This project implements a Convolutional Neural Network (CNN) from scratch using TensorFlow and Keras to classify flower images into five categories:

* Rose
* Tulip
* Daisy
* Sunflower
* Dandelion

The project was developed to understand the core concepts of deep learning, image classification, convolutional layers, pooling layers, activation functions, and multiclass prediction using Softmax.

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* OpenCV
* Matplotlib
* Scikit-Learn
* Seaborn

---

## CNN Architecture

The model was built from scratch using:

1. Conv2D (32 Filters, ReLU)
2. MaxPooling2D
3. Conv2D (64 Filters, ReLU)
4. MaxPooling2D
5. Flatten Layer
6. Dense Layer (64 Neurons, ReLU)
7. Output Layer (5 Classes, Softmax)

---

## Training Configuration

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 20
* Batch Size: 2
* Image Size: 180 × 180

---

## Model Evaluation

The model training demonstrated successful learning on the provided flower images and generated:

* Accuracy Curve
* Loss Curve
* Confusion Matrix
* Class Predictions

Note: This implementation was created for educational purposes using a very small sample dataset. For production-level performance, a significantly larger dataset would be required.

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Building CNN models from scratch
* Understanding convolution and pooling operations
* Applying ReLU and Softmax activation functions
* Training image classification models using TensorFlow/Keras
* Evaluating performance using confusion matrices and visualizations

---

## Future Improvements

* Train on a larger flower dataset
* Apply data augmentation techniques
* Implement transfer learning using pretrained models
* Improve model generalization and validation performance

---

## Author

Khawaja Fahad Shahid

Aspiring AI & Machine Learning Engineer

Skills:
- Deep Learning
- Computer Vision
- TensorFlow
- Python
- Machine Learning
- Natural Language Processing
