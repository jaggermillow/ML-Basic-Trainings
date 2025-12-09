# ML-Basic-Trainings
KNN Student Mark Prediction
KNN Banner Python License
Overview
This repository contains a Jupyter Notebook demonstrating a simple K-Nearest Neighbors (KNN) classification model to predict whether a student will pass or fail based on their number of courses and study time. The model uses a threshold of 25 marks to determine pass (1) or fail (0).
The dataset (Student_Marks.csv) includes 100 student records with features:

number_courses: Number of courses taken (integer).
time_study: Hours spent studying (float).
Marks: Final marks achieved (float).

The KNN model achieves an accuracy of 95% on the test set.
Features

Data loading and exploration using Pandas.
Binary classification (pass/fail) using scikit-learn's KNN.
Train-test split with 80/20 ratio.
Model evaluation with accuracy score.
Visualization of predictions vs. actual values.

Requirements
To run the notebook, you'll need:

Python 3.10+
Libraries:
numpy
pandas
scikit-learn
jupyter (for running the notebook)


Install dependencies via:
Bashpip install numpy pandas scikit-learn jupyter
Dataset
The dataset (Student_Marks.csv) is a small CSV file with 100 rows and 3 columns. Example rows:

























number_coursestime_studyMarks34.50819.20240.0967.734.........
A new target column pass_fail is derived:

1 if Marks >= 25
0 otherwise

Source: (Assuming it's a public dataset; if not, add your source here.)
Usage

Clone the repository:Bashgit clone https://github.com/yourusername/knn-student-mark-prediction.git
cd knn-student-mark-prediction
Ensure Student_Marks.csv is in the same directory as the notebook.
Launch Jupyter Notebook:Bashjupyter notebook
Open KNN student mark prediction.ipynb and run the cells sequentially.
The notebook will:
Load and preprocess the data.
Train a KNN model (k=3).
Evaluate on test data.
Print accuracy and a sample of predictions.


Example output:
textmodel accuracy : 95.0 %
Model Details

Algorithm: K-Nearest Neighbors (KNN) Classifier.
Hyperparameters: n_neighbors=3 (default Euclidean distance).
Training Split: 80% train, 20% test (random_state=42 for reproducibility).
Features: number_courses, time_study.
Target: pass_fail (binary).
Performance: 95% accuracy on test set.

To experiment:

Change n_neighbors in the notebook.
Try different splits or add more features if extending the dataset.

Results
The model correctly classifies 19 out of 20 test samples (95% accuracy). Here's a snippet of predictions:





























number_coursestime_studygercek(pass_fail)predict53.1970076.04911............
For full results, run the notebook.
Contributing
Contributions are welcome! Feel free to:

Fork the repo.
Create a feature branch (git checkout -b feature/YourFeature).
Commit changes (git commit -m 'Add YourFeature').
Push to the branch (git push origin feature/YourFeature).
Open a Pull Request.

Please ensure code follows PEP8 standards and add tests if possible.
License
This project is licensed under the MIT License - see the LICENSE file for details.
Acknowledgments

Built with scikit-learn and Jupyter.
Dataset: Student Marks Dataset
