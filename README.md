# KNN Student Mark Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue" />
  <img src="https://img.shields.io/badge/KNN-Classifier-green" />
  <img src="https://img.shields.io/badge/Accuracy-95%25-success" />
</p>

---

## Overview

This repository contains a Jupyter Notebook demonstrating a simple **K-Nearest Neighbors (KNN)** classification model to predict whether a student will pass or fail based on their number of courses and study time. The model uses a threshold of **25 marks** to determine:

- **1 → Pass**
- **0 → Fail**

The dataset (**Student_Marks.csv**) includes 100 student records with the following features:

- **number_courses**: Number of courses taken (integer)  
- **time_study**: Hours spent studying (float)  
- **Marks**: Final score obtained (float)

The KNN model achieves **95% accuracy** on the test set.

---

## Features

- Data loading and exploration using Pandas  
- Binary classification (pass/fail) using scikit-learn’s KNN  
- Train-test split with an 80/20 ratio  
- Model evaluation with accuracy score  
- Visualization of predictions vs. actual values  

---

## Requirements

To run the notebook, you'll need:

- **Python 3.10+**
- **Libraries:**
  - numpy  
  - pandas  
  - scikit-learn  
  - jupyter  

Install dependencies with:

```bash
pip install numpy pandas scikit-learn jupyter

```
## Dataset ##

The dataset (Student_Marks.csv) contains 100 rows and 3 columns:
| number_courses | time_study | Marks  |
| -------------- | ---------- | ------ |
| 3              | 4.508      | 19.202 |
| 4              | 0.096      | 7.734  |
| ...            | ...        | ...    |

A new target column pass_fail is derived:

- 1 if Marks >= 25

- 0 otherwise

Dataset source: Add your dataset source here if applicable.

## Usaage ##
- Clone the *repoistory*:

```bash

git clone https://github.com/yourusername/knn-student-mark-prediction.git
cd knn-student-mark-prediction

```
- Ensure *Student_Marks.csv* is in the same directory as the notebook.

**Launch Jupyter Notebook:**

```bash
jupyter notebook
```

- Open KNN student mark prediction.ipynb and run the cells sequentially.

### The notebook will:

- Load and preprocess the data

- Train a *KNN model (k = 3)*

- Evaluate on *test data*

- Print *accuracy* and sample predictions

#### Example output:
```bash
model accuracy : 95.0 %
```

## Model Details

- Algorithm: *K-Nearest Neighbors* ```(KNN) ```

- Hyperparameters: ```n_neighbors = 3 ```

- Distance metric: *Euclidean* ```(default)```

- Training *split*: 80% train, 20% test ```(random_state = 42)```

- Features:``` number_courses, time_study```

- Target:``` pass_fail (binary)```

- Performance: 95% *accuracy* on test set

## To experiment:

- Change ```n_neighbors```

- Try different ```train-test splits```

- Add more features if extending the dataset

- Try different train-test splits

- Add more features if extending the dataset

# Results
### The model correctly classifies 19 out of 20 test samples (95% accuracy).
#### Sample predictions:

| number_courses | time_study | actual(pass_fail) | predict |
| -------------- | ---------- | ----------------- | ------- |
| 5              | 3.197      | 0                 | 0       |
| 7              | 6.049      | 1                 | 1       |
| ...            | ...        | ...               | ...     |

**Run the notebook to view full results.**

### Contributing
#### Contributions are welcome. To contribute:

- Fork the repository

- Create a feature branch:

```
git checkout -b feature/YourFeature
```

- **Commit your changes:**

```
git commit -m "Add YourFeature"
```

- **Push the branch:**

```
git push origin feature/YourFeature
```

**Open a Pull Request**

***Please follow PEP8 standards and add tests when possible.***
