# Credit Card Fraud Detection (Machine Learning)

Simple, end‑to‑end examples for detecting fraudulent credit card transactions using classic machine learning models. The project loads the well‑known Kaggle dataset and trains/evaluates four models, so you can compare their performance and reuse the code in your own work.

## What this project does
- Trains and evaluates:
  - K‑Nearest Neighbors (KNN)
  - Logistic Regression (LR)
  - Support Vector Machine (SVM)
  - Decision Tree (DT)
- Uses the Kaggle credit card fraud dataset where most features are anonymized via PCA; `Class` is the target (1 = fraud, 0 = not fraud).
- Provides Jupyter notebooks with clean, readable steps: load data, split, train, evaluate, and visualize results.

## Dataset
- Source: Kaggle — `Credit Card Fraud Detection` (`mlg-ulb/creditcardfraud`).
- Shape: 284,807 rows × 31 columns.
- Columns: `Time`, `Amount`, `V1`…`V28` (PCA components), and `Class` (label).

Dataset link: `https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud`

## Quick start
1) Install Python packages
```
python3 -m pip install -U pip
python3 -m pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn jupyter nbconvert
```

2) Place the dataset CSV
- Option A (recommended): copy `creditcard.csv` into the notebooks folder:
  ``Credit Card Fraud Detection Using Machine Learning/Code/``
  so the notebooks can load it with `pd.read_csv('creditcard.csv')`.
- Option B: keep the CSV elsewhere and change the read path in the notebooks, e.g.:
  ```python
  pd.read_csv('/absolute/path/to/creditcard.csv')
  ```

3) Run the notebooks
- Open each notebook in Jupyter and run all cells, or execute headlessly:
```
jupyter nbconvert --to notebook --inplace --execute "Credit Card Fraud Detection Using Machine Learning/Code/Credit Card Fraud Detection - Logistic Regression.ipynb"
jupyter nbconvert --to notebook --inplace --execute "Credit Card Fraud Detection Using Machine Learning/Code/Credit Card Fraud Detection - Support Vector Machines.ipynb"
jupyter nbconvert --to notebook --inplace --execute "Credit Card Fraud Detection Using Machine Learning/Code/Credit Card Fraud Detection - Decision Tree.ipynb"
jupyter nbconvert --to notebook --inplace --execute "Credit Card Fraud Detection Using Machine Learning/Code/Credit Card Fraud Detection - K-Nearest Neighbor.ipynb"
```

## What results to expect
- Metrics such as accuracy, precision/recall, F1, and confusion matrices.
- Basic visualizations (e.g., class imbalance, ROC/AUC where applicable).
- A comparison of the four models on the same train/test split.

Note: The dataset is highly imbalanced (very few fraud cases). Accuracy alone can be misleading; monitor recall and AUC.

## Repository layout
- `Credit Card Fraud Detection Using Machine Learning/Code/`: four Jupyter notebooks (one per model).
- `creditcard.csv`: dataset CSV (you can keep it at repo root or inside `Code/`).
- `Report`, `Model`, `Presentation`, `Project Proposal`: documents summarizing methodology and results.

## Troubleshooting
- File not found: ensure `creditcard.csv` is in the same folder as the notebook or update the path.
- Long runtime: SVM and KNN can take longer; you can sample the data for quick tests.
- Dependency conflicts: if you use other ML stacks (e.g., TensorFlow), pin `numpy` to a compatible version or use a clean virtual environment.

## License
See `LICENSE` in this repository.

---

## Original README

 ## ABSTRACT
Credit card fraud is a significant problem, with billions of dollars lost each year. Machine learning can be used to detect credit card fraud by identifying patterns that are indicative of fraudulent transactions. Credit card fraud refers to the physical loss of a credit card or the loss of sensitive credit card information. Many machinelearning algorithms can be used for detection. This project proposes to develop a machine-learning model to detect credit card fraud. The model will be trained on a dataset of historical credit card transactions and evaluated on a holdout dataset of unseen transactions.
<br>
<br>
<b>Keywords:</b> Credit Card Fraud Detection, Fraud Detection, Fraudulent Transactions, K- Nearest Neighbors, Support Vector Machine, Logistic Regression, Decision Tree.

<br>
<br>

## Overview

With the increase of people using credit cards in their daily lives, credit card companies should take special care of the security and safety of the customers. According to (Credit card statistics 2021), the number of people using credit cards worldwide was 2.8 billion in 2019; also, 70those users own a single card. Reports of Credit card fraud in the U.S. rose by 44.7in 2020. There are two kinds of credit card fraud, and the first is having a credit card account opened under your name by an identity thief. Reports of this fraudulent behaviour increased 48to 2020. The second type is when an identity thief uses an existing account you created, usually by stealing the
information on the credit card. Reports on this type of Fraud increased 9to 2020(Daly, 2021). Those statistics caught We’s attention as the numbers have increased drastically and rapidly throughout the years, which motivated We to resolve the issue analytically by using different machine learning methods to detect fraudulent credit card transactions within numerous transactions.

<br>
<br>

## Project goals

The main aim of this project is the detection of fraudulent credit card transactions, as it is essential to figure out the fraudulent transactions so that customers do not get charged for the purchase of products that they did not buy. Fraudulent Credit card transactions will be detected with multiple ML techniques. Then, a comparison will be made between the outcomes and results of each method to find the best and most suited model for detecting fraudulent credit card transactions; graphs and numbers will also be provided. In addition, it explores previous literature and different
techniques used to distinguish Fraud within a dataset.


<br>
<br>

## Data Source

The dataset was retrieved from an open-source website, Kaggle.com. It contains data on transactions made in 2013 by European credit card users in two days only. Thedataset consists of 31 attributes and 284,808 rows. Twenty-eight attributes are numeric variables that, due to the confidentiality and privacy of the customers, have been transformed using PCA transformation; the three remaining attributes are ”Time”, which contains the elapsed seconds between the first and other transactions
of each Attribute, ”Amount” is the amount of each transaction, and the final attribute “Class” which contains binary variableswhere “1” is a case of fraudulent transaction, and “0” is not as case of fraudulent transaction.
<br>
<br>
<b>Dataset: </b>
<a href="https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud">kaggle Dataset</a>

<br>
<br>

## Algorithm 
1. K-Nearest Neighbor (KNN)
2. Logistic Regression (L.R.)
3. Support Vector Machine (SVM)
4. Decision Tree (D.T.)


<br>
<br>

## Future Work 
There are many ways to improve the model, such as using it on different datasets with various sizes and data types or by changing the data splitting ratio and viewing it from a different algorithm perspective. An example can be merging telecom datato calculate the location of people to have better knowledge of the location of the card owner while his/her credit card is being used; this will ease the detection because if the card owner is in Dubai and a transaction of his card was made in Abu Dhabi, it
will easily be detected as Fraud.

<br>
<br>

## Conclusion
In conclusion, the main objective of this project was to find the most suited model for creditcard fraud detection in terms of the machine learning techniques chosen for the project. It was met by building the four models and finding the accuracies of them all; the best in terms of accuracy is KNN and Decision Tree, which scored 100 on credit card fraud and increased the customer’s satisfaction as it will provide themwith a better experience and feeling secure.

