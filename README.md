# Face-Recognition-PCA-ANN
Face recognition system using PCA (Eigenfaces) and a neural network classifier, built from scratch in Python
# Face Recognition using PCA + ANN

A face recognition system implementing the classical Eigenfaces algorithm 
(Turk & Pentland, 1991) from scratch using NumPy and SciPy, combined with 
a neural network classifier for identification.

## Features
- PCA-based dimensionality reduction (mean face, covariance, eigenfaces)
- Custom implementation of the surrogate covariance method
- ANN classifier (MLPClassifier) for multi-class face recognition
- Imposter detection using reconstruction error thresholding
- Accuracy vs. k-value analysis with visualizations

## Results
- Best accuracy: 55.56% at k=75
- Imposter detection rate: 100%

## Tech Stack
Python, NumPy, OpenCV, SciPy, Scikit-learn, Matplotlib
