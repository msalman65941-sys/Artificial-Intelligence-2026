# Artificial Intelligence — Coursework & Lab Repository

A practical collection of Python programming exercises, AI laboratory work, Jupyter notebooks, and machine-learning implementations completed as part of the **BS Artificial Intelligence** coursework.

This repository follows the learning journey from foundational Python programming to data-driven problem solving and introductory machine-learning workflows.

## Repository Overview

| Area | Topics and practical work |
|---|---|
| Python Fundamentals | Basic programming, input/output, variables, expressions, conditions, loops, and functions |
| Python Data Structures | Lists, tuples, sets, dictionaries, indexing, slicing, and collection operations |
| Functions & Problem Solving | Modular programming, reusable functions, calculations, and validation |
| Object-Oriented Programming | Classes, objects, constructors, attributes, and methods |
| File & Data Handling | Working with structured data and practical datasets |
| Graph Algorithms | Breadth-First Search (BFS) and Depth-First Search (DFS) |
| Data Analysis | Dataset loading, exploration, feature and target identification |
| Decision Trees | Entropy, information gain, tree training, prediction, and evaluation |
| Model Evaluation | Accuracy, precision, recall, F1-score, confusion matrix, and visual analysis |

## Labs and Practical Work

### Python Programming Foundations
The early labs contain Python exercises and notebook-based practice covering:

- Variables, data types, expressions, and user input.
- Conditional statements and loops.
- Functions and reusable program logic.
- Lists, tuples, sets, and dictionaries.
- List indexing, slicing, appending, deleting, and nested collections.
- Set operations such as union, intersection, difference, and membership testing.
- Writing small interactive programs, including a menu-driven calculator.

### Functions, Data Handling & Problem Solving
Practical exercises also demonstrate:

- Breaking a problem into smaller functions.
- Working with student and record-style data.
- Input validation and basic error handling.
- Organizing code into reusable modules.
- Reading and processing structured data.

### Graph Traversal
Graph-based practical work includes:

- Representing a graph through an adjacency structure.
- Tracking visited vertices.
- Implementing Breadth-First Search (BFS) with a queue.
- Implementing Depth-First Search (DFS) using recursion.

### Decision Tree — Diabetes Dataset
The Week 12 work applies Decision Tree classification to the supplied diabetes dataset.

**Implementation includes:**
- Loading and exploring the CSV dataset with Pandas.
- Inspecting rows, columns, target distribution, missing cells, and zero-valued measurements.
- Calculating entropy using the information-theory formula.
- Demonstrating information gain and weighted child entropy.
- Training an entropy-based Decision Tree classifier.
- Evaluating the model using accuracy, precision, recall, F1-score, and a confusion matrix.
- Visualizing the decision tree and feature importance.
- Saving the trained model and generating a sample prediction.

**Dataset:** Diabetes dataset (768 records, 8 input features, and an Outcome target), as documented in the Week 12 lab.

> The Week 12 implementation uses scikit-learn's entropy-based DecisionTreeClassifier. It demonstrates entropy-driven splitting concepts; it is not presented as a strict implementation of the classic ID3 algorithm.

### Decision Tree — Multiple Datasets
The Week 13 notebook extends Decision Tree practice to three classification datasets:

1. **Heart Failure Prediction** — target: `HeartDisease`
2. **Telco Customer Churn** — target: `Churn`
3. **Mushroom Classification** — target: `class`

The lab includes a Jupyter notebook, dataset folder, dependency list, and a helper script for downloading datasets through the Kaggle API.

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **Python** | Main programming language for practical exercises |
| **Jupyter Notebook** | Interactive coding, explanations, and lab experiments |
| **Visual Studio Code** | Code editing and project development |
| **NumPy** | Numerical and array operations where required |
| **Pandas** | Dataset loading and data analysis |
| **Matplotlib** | Charts and model visualizations |
| **Scikit-learn** | Decision Tree training, data splitting, and model evaluation |
| **Joblib** | Saving and loading trained machine-learning models |
| **Kaggle API** | Downloading datasets for the multi-dataset lab |
| **Git & GitHub** | Version control and source-code hosting |

## Repository Structure

The repository is organized by lab number. Each folder contains the relevant scripts, notebooks, datasets, or generated outputs.

```text
Artificial-Intelligence-2026/
│
├── Lab 2/
├── Lab 3/
├── Lab 4/
├── Lab 5/
├── Lab 6/
├── Lab 11/
├── Lab 12/
│   ├── diabetes.csv
│   ├── task_01_dataset_exploration.py
│   ├── task_02_entropy_information_gain.py
│   ├── task_03_train_decision_tree.py
│   ├── task_04_evaluation_visualization.py
│   ├── task_05_predict_sample.py
│   ├── utils.py
│   ├── run_all.py
│   ├── model/
│   └── outputs/
│
├── Lab 13/
│   ├── data/
│   ├── model/
│   ├── outputs/
│   ├── requirements.txt
│   ├── download_datasets.py
│   └── DecisionTree_Lab.ipynb
│
└── README.md
```

*The folder names above reflect the lab organization; individual filenames are kept inside their respective folders.*

## Getting Started

### Requirements
- Python 3
- Visual Studio Code or Jupyter Notebook
- Required Python libraries for the specific lab

### Run a Python script

Open the repository folder in a terminal and run a selected script:

```bash
python "Lab 2/Lab_2_Task_3.py"
```

### Run a Jupyter Notebook

1. Open the repository in Visual Studio Code or Jupyter.
2. Open the required `.ipynb` file.
3. Select a Python kernel.
4. Run the cells in sequence.

### Run the Week 12 Decision Tree tasks

Open the `Lab 12` directory and install its listed dependencies:

```bash
python -m pip install -r requirements.txt
python run_all.py
```

### Run the Week 13 notebook

1. Open the `Lab 13` folder.
2. Install dependencies from `requirements.txt`.
3. Ensure the three required CSV datasets are available in `data/`.
4. Open the Decision Tree notebook and run the cells from top to bottom.

The optional `download_datasets.py` helper requires configured Kaggle API credentials.

## Learning Outcomes

The practical work in this repository demonstrates experience with:

- Translating programming problems into Python solutions.
- Using Python's built-in data structures and reusable functions.
- Organizing code into modules and notebooks.
- Traversing graph structures using BFS and DFS.
- Loading, inspecting, and preparing datasets.
- Understanding entropy and information gain.
- Training and evaluating introductory classification models.
- Interpreting model metrics and visualizations.
- Saving and reusing trained machine-learning models.

## Academic Note

This is a learning and coursework repository. It contains individual lab exercises, notebooks, datasets, and model outputs. Implementations are intended for educational practice and should not be treated as production-ready or clinical decision systems.

---

**Coursework:** Artificial Intelligence  
**Primary Language:** Python  
**Repository:** [Artificial-Intelligence-2026](https://github.com/msalman65941-sys/Artificial-Intelligence-2026)
