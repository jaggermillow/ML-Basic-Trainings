KNN Student Mark Prediction

A simple K-Nearest Neighbors (KNN) classification model that predicts whether a student will pass or fail based on the number of courses and time spent studying. A threshold of 25 marks is used to determine pass (1) or fail (0). The project is implemented in a Jupyter Notebook using Python and scikit-learn.

Overview

This repository contains a Jupyter Notebook demonstrating a basic KNN classifier trained on a dataset of 100 students. The dataset includes the following features:

number_courses: Number of courses taken (integer)

time_study: Hours spent studying (float)

Marks: Final marks achieved (float)

A new binary target column, pass_fail, is derived as follows:

1 if Marks >= 25

0 otherwise

The trained KNN model achieves 95% accuracy on the test set.

Features

Data loading and exploration using Pandas

Binary classification (pass/fail) with scikit-learn’s KNN

Train-test split (80/20)

Model evaluation via accuracy score

Visualization of predictions vs. actual values

Requirements

To run this project, you need:

Python 3.10+

Required libraries:

numpy

pandas

scikit-learn

jupyter

Install dependencies:

pip install numpy pandas scikit-learn jupyter

Dataset

The dataset file Student_Marks.csv contains 100 rows and 3 columns.

Example columns:

number_courses   time_study   Marks
3                4.50         19.20
5                2.40         40.09
...


The pass_fail target column is generated inside the notebook.

If the dataset originates from an external source, provide it here.

Usage

Clone the repository:

git clone https://github.com/yourusername/knn-student-mark-prediction.git
cd knn-student-mark-prediction


Make sure Student_Marks.csv is located in the same directory as the notebook.

Start Jupyter Notebook:

jupyter notebook


Open KNN student mark prediction.ipynb and run the cells sequentially.
The notebook will:

Load and preprocess the dataset

Train a KNN classifier (k=3)

Evaluate model performance

Print accuracy and show prediction samples

Example output:

model accuracy : 95.0 %

Model Details

Algorithm: K-Nearest Neighbors (KNN) Classifier

Hyperparameters: n_neighbors = 3

Distance Metric: Euclidean (default)

Train/Test Split: 80% / 20% (random_state=42)

Features: number_courses, time_study

Target: pass_fail (binary)

Model Accuracy: 95%

Opportunity for experimentation:

Adjust n_neighbors

Modify train-test ratios

Extend dataset with more features

Results

The model correctly classifies 19 of 20 test samples (95% accuracy).

Example output snippet:

number_courses   time_study   gercek(pass_fail)   predict
5                3.19         1                   1
...


Run the notebook for complete results.

Contributing

Contributions are welcome. To contribute:

Fork this repository

Create a feature branch:

git checkout -b feature/YourFeature


Commit your changes:

git commit -m "Add YourFeature"


Push the branch:

git push origin feature/YourFeature


Submit a Pull Request

Please ensure code follows PEP8 standards and include tests when possible.

License

This project is licensed under the MIT License. See the LICENSE file for details.
