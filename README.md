# DigitSense-CNN

Handwritten digit classification on the MNIST dataset (0–9) using Python, TensorFlow 2, and Keras. This project compares a baseline fully connected Multilayer Perceptron (MLP) against a regularized Convolutional Neural Network (CNN) as part of practical deep learning coursework.

## Overview
- **Dataset:** MNIST (60,000 training images and 10,000 test images, 28x28 grayscale)
- **Baseline Model:** Fully connected MLP with ReLU hidden layers and Softmax output (~97% test accuracy)
- **CNN Model:** `Conv2D` and `MaxPooling2D` layers with Dropout regularization, learning rate decay, and data augmentation (~99% test accuracy)

## Tech Stack
- Python 3
- TensorFlow 2 / Keras
- NumPy
- Matplotlib

## Quick Start (Google Colab or Jupyter)
1. Open `mnist_keras_cnn.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Run all cells to normalize the MNIST images, train the CNN model, and evaluate accuracy on the 10,000-image test split.

## Attribution & License
Adapted from [amirvalipour-se/Deep-Learning-MNIST](https://github.com/amirvalipour-se/Deep-Learning-MNIST) under the [MIT License](LICENSE).
