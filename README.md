# 📘 MEXE Electives 2 – Final Project
## Predicting the Type of Killing (Philippine Drug War Casualties)

---

## 👥 1. Group Information

| **Group Name** | David & Goliath 😂 |
|:---|:---|
| **Members** | Festijo, John Ryan C. <br> Manalo, Rea Jean A. |
| **Topic** | Philippine Drug War Casualties |
| **Video Link** | [YOUTUBE (UNLISTED) LINK HERE](https://youtu.be/lDS5mi0P7LA) |

---

## 📊 2. Dataset

| **Dataset Title** | Philippine Drug War Casualties |
|:---|:---|
| **Source** | [Kaggle – Philippine Drug War Casualties](https://www.kaggle.com/datasets/sakinak/philippine-drug-war-casualties/data) |
| **Cleaned File Origin** | Our midterm folder (`Festijo_Manalo_Philippine-Drug-War-Casualties`). |
| **Original Cleaned File** | `cleaned_ph_drug_war.csv` |
| **Dataset Size After Cleaning** | **2,320 rows × 43 columns** |

**Feature Distribution:**
- 35 columns used as model inputs.
- 1 column used as the target.

---

## 🎯 3. The Prediction Problem

### Target Column

`Type_of_killing_label`

| **Label** | **Meaning** |
|:---:|:---|
| `1` | Police killing |
| `0` | Unidentified assailant |

### Input Columns (35)

The model uses the following features:

| **Feature Group** | **Description** |
|:---|:---|
| **6 Source Flags** | `Police`, `News`, `Commission on Human Rights`, `Human Rights Groups`, `Church Groups`, `Others` |
| **Month Index** | `month_index`: Month of the incident counted from July 2016 (0) to December 2017 (17), rebuilt from `Date`. |
| **3 City Columns** | One-hot encoded `City_` columns: Caloocan, Manila, Quezon City. |
| **25 Police Station Columns** | One-hot encoded `PS_` columns (Police Station), including `PS_Unknown`. |

*For the six source flags, a value of 1 means that the corresponding source reported the victim.*

### Dropped Columns

The following columns were excluded from the model:

| **Column** | **Reason for Exclusion** |
|:---|:---|
| `Type of killing` | Text column that would leak the answer. |
| `total_sources` | Just the sum of the six source flags. |
| `Year` / `Month` | Midterm-scaled values; rescaled after the train-test split instead. |
| `Date` | Original date column. |
| `is_outlier` | All values were 0. |
| Original City / Police Station columns | Original text columns replaced by one-hot encoded features. |

**Prediction Type:** Classification (two labels).

---

## 🤖 4. Model

### Model Specifications

| **Parameter** | **Description** |
|:---|:---|
| **Model Used** | Logistic Regression (`sklearn.linear_model.LogisticRegression`) |
| **Feature Scaling** | `StandardScaler` |
| **Train-Test Split** | 80% Training / 20% Testing |
| **Random State** | `0` |
| **Stratification** | Stratified split |
| **Training Set** | 1,856 rows |
| **Testing Set** | 464 rows |

### Why This Model?

Our target says how a victim was killed, which is one of two labels, not a number, so a classifier is the right kind of model.

Logistic Regression also gives a probability for every prediction, which lets us see when the model is unsure.

The two classes are almost balanced (1,206 unidentified assailant vs 1,114 police killing), so plain accuracy is a fair measure.

### Feature Scaling

**Yes, `StandardScaler` was used.**

- Fitted on the **training set only**.
- Applied to the test set using the same scaler.
- `month_index` runs from 0 to 17, while the other inputs are 0 or 1.
- Logistic Regression is sensitive to those size differences.

Our midterm had scaled Year/Month on the whole dataset, so we rebuilt and rescaled them after the split to avoid leaking test data.

---

## 📈 5. Results

### Model Performance

**Test Set: 464 Victims**

| **Metric** | **Value** |
|:---|:---:|
| Accuracy | **0.694** (train 0.727) |
| Baseline (always guess the majority class) | 0.519 |
| Precision (Police killing) | 0.692 |
| Recall (Police killing) | 0.655 |
| F1-Score (Police killing) | 0.673 |
| ROC AUC | **0.777** |

### Confusion Matrix

| **Actual / Predicted** | **Unidentified** | **Police Killing** |
|:---|:---:|:---:|
| **Actual: Unidentified** | 176 | 65 |
| **Actual: Police Killing** | 77 | 146 |

### Interpretation of Results

The model gets **322 of 464 victims right (69.4%)**, about 18 points better than blind guessing, so reporting patterns do carry some signal about the type of killing.

- It missed **77 police killings** (called them unidentified).
- It wrongly labelled **65 unidentified cases** as police killings.

The missed police killings are the worse mistake because they hide accountability, but both errors are serious.

> **Important:** About 3 in 10 predictions are wrong, so the score is good enough for a classroom demonstration and **not** good enough for any real decision.

### Result Visualizations

The following visualizations show the model's performance and evaluation:

| **Metrics** | **Confusion Matrix** |
|:---:|:---:|
| ![Metrics](results/metrics.png) | ![Confusion matrix](results/confusion_matrix.png) |

| **ROC Curve** | **Model Coefficients** |
|:---:|:---:|
| ![ROC curve](results/roc_curve.png) | ![Coefficients](results/coefficients.png) |

---

## 🧪 6. Testing on New Data

Four made-up victims that are not in the dataset were used for testing. Inputs are scaled with the same training scaler.

### Prediction Results

| **#** | **Inputs** | **P(Police Killing)** | **Prediction** | **Does It Make Sense?** |
|:---:|:---|:---:|:---|:---|
| **1** | Caloocan, PS 01 Caloocan City, Aug 2016, reported by Police only | 0.168 | Unidentified assailant (83% sure) | **Yes.** This station is mostly unidentified-assailant cases (604 vs 289) and a police-only report fits that pattern. |
| **2** | Manila, PS 03 Moriones, Sep 2016, reported by Police, News, CHR, Human Rights Groups | 0.937 | Police killing (94% sure) | **Yes.** This station is mostly police killings (91 vs 16) and wide watchdog coverage goes with police cases. It is the most "textbook" input. |
| **3** | Quezon City, PS 06 Batasan, Jun 2017, reported by News and Others | 0.443 | Unidentified assailant (56% sure) | **Weak.** Batasan leans unidentified, but News pushes the other way. The model is honestly unsure. |
| **4** | Manila, Unknown station, Nov 2017, reported by News only | 0.406 | Unidentified assailant (59% sure) | **Weak.** With the station unknown there is little to go on, so this result should not be trusted. |

### Observations

The model is only confident when the input matches a strong training pattern (a specific station plus the source mix) and stays near 50% otherwise.

---

## ⚠️ 7. Limitations and Responsible Use

### What This Model Should NOT Be Used For

The model should **NOT** be used for:

- Deciding or suggesting who is responsible for any death.
- Accusing any police unit, station, or person.
- Investigations or court cases.
- Policy decisions or news claims.
- Predicting future killings.

### Who Could Be Harmed If the Prediction Is Wrong?

- **Victims' families:** A wrong label misrepresents how their loved one died.
- **Police officers or stations:** A wrong "police killing" label can unfairly name them, while a wrong "unidentified" label can hide real accountability.

The harm is high because the label concerns a death and responsibility for it.

### Potential Sources of Bias and Unfairness

The following characteristics of the data could affect the model's fairness:

1. The label comes from what sources *reported*, not from verified investigations.
2. Only 3 Metro Manila cities and 18 months, so it does not describe the whole country.
3. News and human-rights sources do not cover all cases equally, and the model learns those habits.
4. **Station imbalance:** Some stations have hundreds of rows, others only a few (PS 08 Project 4 has 2).
5. **Duplicate rows:** Duplicate rows were kept (no victim ID), so about 75% of test rows have an identical twin in the training set. Accuracy is about 70.5% on those and 66.1% on new patterns, so the headline score is slightly optimistic.
6. **Unknown locations:** 77 victims had no recorded Police Station ("Not available") and were grouped as Unknown.

### What Would Be Needed Before Real-World Use?

Before anyone could trust this in a real system, the following would be needed:

- Verified case-level data with a victim ID and confirmed cause of death.
- A wider area and time range.
- A time-based split (train on early months, test on later ones).
- Fairness checks across stations.
- Review by human-rights and legal experts.
- A rule that the model only assists research and never decides.

> **Responsible Use Reminder:** This project is intended for educational and research demonstration purposes only. Its predictions should never be treated as verified findings or used to make real-world decisions.

---

## 💡 8. Key Insights

1. **Model Performance:** The model reaches **69.4% accuracy** and 0.78 ROC AUC, against a 52% baseline, so reporting patterns carry some signal but not enough for real decisions.

2. **Location Does Almost All the Work:** A model using only City and Police Station scores 69.8%, as good as the full model, while the source flags and month alone reach only 64.2%.

3. **Source Flags:** The `Police` flag is useless for this target (police report about 77% of both kinds of killing), so it was not a leakage problem. `News` is the strongest source flag.

4. **Prediction Errors:** The model misses more police killings (77) than it falsely flags (65), and the missed ones are the more harmful mistake.

5. **Duplicate Data:** Keeping duplicate rows from the midterm makes the score a bit optimistic (70.5% on seen patterns vs 66.1% on new ones).

---

## 🚀 9. How to Run

Follow these steps to run the project:

**1. Open the Notebook**

Open the following file in Google Colab:

`notebooks/Philippine_Drug_War_Casualties_Final_Festijo_Manalo.ipynb`

**2. Install Dependencies**

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

*Note: Google Colab already has all of them.*

**3. Upload the Dataset**

Upload `data/cleaned_dataset.csv` when the notebook asks for it (or place it in `data/` next to `notebooks/`).

**4. Run the Notebook**

Select **Runtime → Run all**.

The notebook follows the lecture layout:

| **Part** | **Description** |
|:---:|:---|
| Part 1 | Data Preprocessing |
| Part 2 | Building and training |
| Part 3 | Evaluating |
| Part 4 | Extra checks |
| Part 5 | New data points |
| Part 6 | Conclusion |

The images are saved to the `results/` folder.

---

## 📂 10. Folder Structure

```text
Festijo_Manalo_Philippine_Drug_War_Casualties/
│
├── notebooks/
│   └── Philippine_Drug_War_Casualties_Final_Festijo_Manalo.ipynb
│
├── data/
│   └── cleaned_dataset.csv
│
├── results/
│   ├── metrics.png
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── coefficients.png
│
├── README.md
├── requirements.txt
└── VIDEO_SCRIPT.md
```

---

<p align="center">
  <strong>MEXE Electives 2 – Final Project</strong><br>
  David & Goliath 😂
</p>
