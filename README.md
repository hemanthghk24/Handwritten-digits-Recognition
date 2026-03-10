# Handwritten-digits-Recognition
This project demonstrates a simple handwritten digit recognition system using the famous MNIST dataset. The system is built using a Stochastic Gradient Descent (SGD) Classifier from scikit-learn, trained to identify digits from 0 to 9.

#Project Overview
The goal of this project is to classify handwritten digits based on image input. It involves the following steps:

Data Loading: Importing the MNIST dataset, a large database of handwritten digits.
Data Preprocessing: Preparing the image data for model training.
Model Training: Training an SGDClassifier on the processed MNIST data.
Model Evaluation: Assessing the performance of the trained model.
Prediction: Allowing users to upload their own handwritten digit images for prediction.

#Dataset
The project utilizes the MNIST (Modified National Institute of Standards and Technology) database, a widely used dataset for training various image processing systems. It consists of 70,000 grayscale images of handwritten digits (0-9), each sized 28x28 pixels.

#Model
A Stochastic Gradient Descent (SGD) Classifier is employed for this task. SGD is an efficient estimator for linear classifiers under convex loss functions such as (linear) Support Vector Machines and Logistic Regression. It's particularly well-suited for large-scale datasets.
