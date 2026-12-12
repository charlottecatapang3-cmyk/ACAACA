# Epstein Persons of Interest: Predicting "In Black Book"

## 1. Group Information
- **Group Name:** Bejer & Catapang
- **Members:** [Your first name] Bejer, [Partner's first name] Catapang
- **Topic:** Epstein Files, Persons of Interest List
- **Video Link:** [PASTE VIDEO LINK HERE]

## 2. Dataset
- **Dataset Title:** Epstein Files - Persons of Interest List
- **Source:** https://www.kaggle.com/datasets/wilomentena/epstein-list-persons-of-interest
- **Where the cleaned file came from:** our midterm project, using its cleaning steps (missing `Bio` set to "Not available", missing `Nationality` set to "Unknown", duplicate check). The file is unscaled.
- **Number of rows and columns after cleaning:** 1,264 rows, 9 columns

## 3. The Prediction Problem
- **Target column:** `In Black Book`
- **Input columns:** `Flights`, `Documents`, `Connections`, `Category` (one-hot encoded)
- **Is this a number or a class?** A class (True or False). 942 records are False (74.5%) and 322 are True (25.5%).
- **Left out:** `Name` and `Aliases` (identifiers); `Bio` (233 of 322 True biographies mention "black book", against 1 False, which leaks the answer); `Nationality` (all 743 unknown values are False, which also leaks the answer).

## 4. Model
- **Model used:** Logistic Regression, compared with a `class_weight="balanced"` version
- **Why this model fits our target column:** `In Black Book` is a yes/no label, so we need a classifier rather than a model that predicts a number. Logistic Regression gives a probability for the label and has coefficients we can inspect.
- **Feature scaling used:** Yes. The counts range from 0 to 900, so we used `StandardScaler`, fitted on the training set only.

## 5. Results
80/20 stratified split, `random_state=0`, 253 test records.

| Model | Accuracy | Precision (In book) | Recall (In book) | Missed | False alarms |
|---|---|---|---|---|---|
| Baseline (always "Not in book") | 74.7% | - | 0% | 64 | 0 |
| Logistic Regression (main) | 86.6% | 70.8% | 79.7% | 13 | 21 |
| Balanced (comparison) | 88.5% | 70.6% | 93.8% | 4 | 25 |

10-fold cross-validation: 86.5% (main), 87.8% (balanced).

- **What the numbers mean for our topic:** The model beats the baseline, but about 3 in 10 of its "In book" predictions are wrong. A false alarm is the worse mistake because it links a person to the black book when the record does not, so we kept the plain model as the main one. The score is not good enough for any decision about a real person.

![Metrics](results/metrics.png)
![Confusion matrix](results/confusion_matrix.png)

## 6. Testing on New Data
All records are invented.

| # | Category | Flights | Documents | Connections | Prediction (probability of In book) | Makes sense? |
|---|---|---|---|---|---|---|
| 1 | socialite | 0 | 0 | 0 | In book (99.4%) | Matches the data (all 34 socialites are True) but is overconfident with zero activity. |
| 2 | associate | 12 | 3 | 10 | Not in book (12.3%) | Matches the pattern for associates, but doubtful for someone with this much activity. |
| 3 | academic | 0 | 2 | 0 | Not in book (11.8%) | Reasonable: only 5 of 50 academics are True. |
| Stress test | associate | 0 | 200 | 0 | Not in book (0.9%) | No. More documents should not make it this unlikely. |

## 7. Limitations and Responsible Use
- **Do not use it** to judge, accuse, flag, rank or investigate any person. Appearing in this dataset or in the black book is not evidence of wrongdoing.
- **Who could be harmed:** a person wrongly predicted "In book" could suffer serious damage to reputation, work and safety. The data also includes real people whose biographies mention victims or accusers, so careless use could expose or re-traumatize them.
- **Bias in the data:** the list was compiled by a third party and we have not verified it. `Category` was assigned by whoever built the dataset, and some groups are very one-sided (all 34 socialites are True), possibly because of how names were collected.
- **Weak inputs:** `Category` alone scores 87.0%, while the three counts alone score 75.1%. 997 of 1,264 records have zero in all three counts. The correlated counts give misleading negative coefficients for `Flights` and `Documents`.
- **Before anyone could trust it:** verified records from primary sources, documented rules for assigning categories and counting, testing on independent data, a check of errors per group, and human review. Even then it should not be used to make decisions about individuals.

## 8. Key Insights
1. Logistic Regression reached 86.6% accuracy against a 74.7% baseline.
2. `Category` carries almost all of the predictive power.
3. `Bio` and `Nationality` would have leaked the answer.
4. Class weighting cut missed cases from 13 to 4, at the cost of 4 more false alarms.
5. A good accuracy score did not guarantee sensible predictions, as the stress test shows.

## 9. How to Run
1. Open `notebooks/EpsteinFiles_Final_Bejer_Catapang.ipynb` in Google Colab.
2. Install dependencies if needed: `pip install -r requirements.txt`.
3. Choose **Runtime > Run all**, and upload `data/cleaned_dataset.csv` when asked.
4. Images are saved in `results/`.
bryll
