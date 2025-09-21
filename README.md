MNIST Digit Recognition Project

Overview

This project is an enhanced Jupyter notebook for handwritten digit recognition using the MNIST dataset. The original notebook (Untitled4.ipynb) has been expanded to include comprehensive data exploration, preprocessing, model building (simple feedforward Neural Network and advanced Convolutional Neural Network), evaluation, visualization, and hyperparameter tuning. It demonstrates a full machine learning workflow for image classification using TensorFlow/Keras.
The goal is to classify grayscale images of digits (0-9) with high accuracy. The simple NN achieves ~97% test accuracy, while the CNN reaches ~99%.
Requirements

Python 3.8+
TensorFlow 2.x (includes Keras)
NumPy
Pandas
Matplotlib
Scikit-learn
Keras Tuner (for hyperparameter tuning)

Installation

Clone or download the repository/notebook.
Create a virtual environment (optional but recommended):
textpython -m venv mnist_env
source mnist_env/bin/activate  # On Windows: mnist_env\Scripts\activate

Install dependencies:
textpip install tensorflow numpy pandas matplotlib scikit-learn keras-tuner

For GPU support (optional): Ensure CUDA and cuDNN are installed if using TensorFlow with GPU acceleration.

Dataset

Source: Built-in TensorFlow/Keras (tensorflow.keras.datasets.mnist).
Description: 70,000 grayscale images (28x28 pixels) of handwritten digits.

Training: 60,000 images.
Test: 10,000 images.


Labels: Integers 0-9 (balanced classes).
No external download needed; loaded automatically.

Usage

Launch Jupyter Notebook:
textjupyter notebook

Open mnist_digit_recognition_enhanced.ipynb (or the provided notebook).
Run cells sequentially:

Cells 1-9: Data loading and exploration.
Cells 10-19: Simple NN training and evaluation.
Cells 20-22: CNN training.
Cells 23-25: Hyperparameter tuning.


Expected runtime: ~5-10 minutes on CPU (faster on GPU).

Notebook Structure
The notebook is organized into sections with markdown explanations and code cells:

Introduction: Project title and overview.
Data Loading & Exploration:

Load MNIST.
Visualize single images and one per class.
Check unique labels and class distribution histogram.


Data Preprocessing:

Flatten images to 1D vectors.
Normalize pixels (0-1).
One-hot encode labels.


Simple Feedforward Neural Network:

Build MLP with 128/64 hidden layers.
Train for 10 epochs.
Plot training history (accuracy/loss).


Model Evaluation:

Test accuracy and loss.
Confusion matrix visualization.
Display misclassified examples.


Advanced Convolutional Neural Network (CNN):

Reshape data for 2D input.
Build CNN with Conv2D, MaxPooling, Dropout.
Train and evaluate (superior performance).


Hyperparameter Tuning:

Use Keras Tuner to optimize learning rate and units.
Search for best model.


Conclusion: Summary of results and next steps.

Results

Simple NN: Test accuracy ~97%, suitable for baseline.
CNN: Test accuracy ~99%, leverages spatial hierarchies in images.
Tuning: Improves validation accuracy by 1-2% (e.g., best LR ~0.001, units=128).
Visualizations: Include plots for distributions, training curves, confusion matrices, and predictions.

ModelTest AccuracyParametersTraining Time (CPU)Simple NN~97%~50K~2 minCNN~99%~120K~3 minTuned NN~98%Variable~5 min (search)
Potential Extensions

Data augmentation (e.g., rotations) for robustness.
Transfer learning with pre-trained models (e.g., MobileNet).
Deployment: Save model with model.save('mnist_model.h5') and load for inference.
Advanced metrics: Precision, recall, F1-score per class.
