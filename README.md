# Decision_Tree-using-Iris-Dataset


This project demonstrates how to train and visualize a **Decision Tree Classifier** using the famous **Iris dataset** with scikit-learn.

📌 Project Overview

The Iris dataset is a well-known dataset in machine learning, containing **150 samples** of iris flowers, each described by 4 features:

* Sepal length
* Sepal width
* Petal length
* Petal width

Each sample belongs to one of three species:

* *Setosa*
* *Versicolor*
* *Virginica*

We use a **Decision Tree Classifier** to model and classify the flowers, then visualize the resulting tree structure.

⚙️ Requirements

Make sure you have Python 3 installed along with the following libraries:

```bash
pip install scikit-learn matplotlib
```

 🚀 How to Run

1. Clone or download this repository.
2. Run the Python script:

   bash
   python decision_tree_iris.py
  
3. A visualization of the trained decision tree will appear in a matplotlib window.

📊 Output

The script will display a **decision tree plot** where:

* Nodes represent decision rules based on flower features.
* Leaves represent predicted flower species.
* Colors indicate classification outcomes.

Example visualization:

> "Decision Tree trained on Iris data" (colored tree with rules and class labels).

📚 References

* [Scikit-learn Documentation](https://scikit-learn.org/stable/modules/tree.html)
* [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris)
