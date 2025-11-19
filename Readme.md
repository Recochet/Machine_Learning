# Traffic Sign Classification – COMP30027 Project 2 (2025)

##  Project Overview

This project is part of the University of Melbourne’s COMP30027 Machine Learning subject. The goal is to build classifiers to recognize German traffic signs using extracted image features. Multiple machine learning models are trained, evaluated, and submitted to a private Kaggle competition for assessment.

## Project Structure

MachineLearning_Asmt2/
├── A2(1)/ # Contains provided training and testing features
├── results/ # (Optsional) Stores intermediate results
├── *.ipynb # Jupyter notebooks for each model
│ ├── data_prelook.ipynb
│ ├── KNN.ipynb
│ ├── SVM.ipynb
│ ├── MLP.ipynb
│ ├── RF.ipynb
│ └── deepstacking.ipynb
├── *.csv # Submission files for Kaggle
│ ├── KNN_submission.csv
│ ├── SVM_submission.csv
│ ├── MLP_submission.csv
│ ├── RF_submission.csv
│ └── deep_stacking_submission.csv
├── *.png # Visualizations of training results
│ ├── accuracy_plot.png
│ ├── loss_plot.png
│ ├── confusion_matrix.png
│ └── worst_classes.png
└── README.md # This file

## Implemented Models

This project implements and compares the performance of several classifiers using `scikit-learn` and `Keras`. Each notebook contains model training, validation, and submission generation.

| Model                     | Notebook             | Description                                    |
|--------------------------|----------------------|------------------------------------------------|
| K-Nearest Neighbors (KNN)| `KNN.ipynb`          | Basic distance-based classifier                |
| Support Vector Machine   | `SVM.ipynb`          | Grid-searched SVM with tuned hyperparameters   |
| Multi-Layer Perceptron   | `MLP.ipynb`          | Neural network with Keras and dropout layers   |
| Random Forest            | `RF.ipynb`           | Tree-based ensemble model                      |
| Stacking Ensemble        | `deepstacking.ipynb` | Combines outputs from base models              |

---

## Submission Format (Kaggle)

Each model outputs a CSV file formatted for the Kaggle competition:

```csv
id,ClassId
661,12
4477,16
...