# 📘 MEXE Electives 2 – Final Project: Predicting the Type of Killing (Philippine Drug War Casualties)

## 1. Group Information
- **Group Name:** David & Goliath 😂
- **Members:** Festijo, John Ryan C. | Manalo, Rea Jean A.
- **Topic:** Philippine Drug War Casualties
- **Video Link:** `PASTE YOUR YOUTUBE (UNLISTED) OR GOOGLE DRIVE LINK HERE`  ← required, no link means no grade for the video and testing sections

## 2. Dataset
- **Dataset Title:** Philippine Drug War Casualties
- **Source (URL or reference):** https://www.kaggle.com/datasets/sakinak/philippine-drug-war-casualties/data
- **Where the cleaned file came from:** Our midterm folder (`Festijo_Manalo_Philippine-Drug-War-Casualties`). The midterm file `cleaned_ph_drug_war.csv` is stored here as `data/cleaned_dataset.csv`.
- **Number of rows and columns after cleaning:** 2,320 rows × 43 columns (35 columns are used as model inputs, 1 as the target)

## 3. The Prediction Problem
- **Target column:** `Type_of_killing_label` (1 = Police killing, 0 = Unidentified assailant)
- **Input columns (35):**
  - 6 source flags (1 = that source reported the victim): `Police`, `News`, `Commission on Human Rights`, `Human Rights Groups`, `Church Groups`, `Others`
  - `month_index`: month of the incident counted from July 2016 (0) to December 2017 (17), rebuilt from `Date`
  - 3 one-hot `City_` columns (Caloocan, Manila, Quezon City)
  - 25 one-hot `PS_` columns (Police Station, including `PS_Unknown`)
- **Columns dropped:** `Type of killing` (text, would leak the answer), `total_sources` (just the sum of the six flags), midterm-scaled `Year`/`Month` (rescaled after the split instead), `Date`, `is_outlier` (all 0), and the original text City / Police Station columns.
- **Is this a number or a class?** A **class** (two labels).

## 4. Model
- **Model used:** Logistic Regression (`sklearn.linear_model.LogisticRegression`)
- **Why this model fits our target column:** Our target says how a victim was killed, which is one of two labels, not a number, so a classifier is the right kind of model. Logistic Regression also gives a probability for every prediction, which lets us see when the model is unsure. The two classes are almost balanced (1,206 unidentified assailant vs 1,114 police killing), so plain accuracy is a fair measure.
- **Feature scaling used:** Yes, `StandardScaler`, fitted on the **training set only** and applied to the test set. `month_index` runs 0 to 17 while the other inputs are 0 or 1, and Logistic Regression is sensitive to those size differences. Our midterm had scaled Year/Month on the whole dataset, so we rebuilt and rescaled them after the split to avoid leaking test data.
- **Split:** 80% train / 20% test, `random_state=0`, stratified (1,856 train rows, 464 test rows).

## 5. Results
- **Metrics (test set, 464 victims):**

| Metric | Value |
|---|---|
| Accuracy | **0.694** (train 0.727) |
| Baseline (always guess the majority class) | 0.519 |
| Precision / Recall / F1 (Police killing) | 0.692 / 0.655 / 0.673 |
| ROC AUC | 0.777 |

| | Predicted: Unidentified | Predicted: Police killing |
|---|---|---|
| **Actual: Unidentified** | 176 | 65 |
| **Actual: Police killing** | 77 | 146 |

- **What the numbers mean for our topic:** The model gets 322 of 464 victims right (69.4%), about 18 points better than blind guessing, so reporting patterns do carry some signal about the type of killing. It missed 77 police killings (called them unidentified) and wrongly labelled 65 unidentified cases as police killings. The missed police killings are the worse mistake because they hide accountability, but both errors are serious. About 3 in 10 predictions are wrong, so the score is good enough for a classroom demonstration and **not** good enough for any real decision.

![Metrics](results/metrics.png)
![Confusion matrix](results/confusion_matrix.png)
![ROC curve](results/roc_curve.png)
![Coefficients](results/coefficients.png)

## 6. Testing on New Data
Four made-up victims that are not in the dataset (inputs are scaled with the same training scaler).

| # | Inputs | P(Police killing) | Prediction | Does it make sense? |
|---|---|---|---|---|
| 1 | Caloocan, PS 01 Caloocan City, Aug 2016, reported by Police only | 0.168 | Unidentified assailant (83% sure) | Yes. This station is mostly unidentified-assailant cases (604 vs 289) and a police-only report fits that pattern. |
| 2 | Manila, PS 03 Moriones, Sep 2016, reported by Police, News, CHR, Human Rights Groups | 0.937 | Police killing (94% sure) | Yes. This station is mostly police killings (91 vs 16) and wide watchdog coverage goes with police cases. It is the most "textbook" input. |
| 3 | Quezon City, PS 06 Batasan, Jun 2017, reported by News and Others | 0.443 | Unidentified assailant (56% sure) | Weak. Batasan leans unidentified, but News pushes the other way. The model is honestly unsure. |
| 4 | Manila, Unknown station, Nov 2017, reported by News only | 0.406 | Unidentified assailant (59% sure) | Weak. With the station unknown there is little to go on, so this result should not be trusted. |

The model is only confident when the input matches a strong training pattern (a specific station plus the source mix) and stays near 50% otherwise.

## 7. Limitations and Responsible Use
- **What this model should NOT be used for:** Deciding or suggesting who is responsible for any death, accusing any police unit, station or person, investigations, court cases, policy decisions, news claims, or predicting future killings.
- **Who could be harmed if the prediction is wrong, and how badly:** Victims' families (a wrong label misrepresents how their loved one died), and police officers or stations (a wrong "police killing" label can unfairly name them, while a wrong "unidentified" label can hide real accountability). The harm is high because the label concerns a death and responsibility for it.
- **What in the data could make the model unfair or biased:**
  - The label comes from what sources *reported*, not from verified investigations.
  - Only 3 Metro Manila cities and 18 months, so it does not describe the whole country.
  - News and human-rights sources do not cover all cases equally, and the model learns those habits.
  - Station imbalance: some stations have hundreds of rows, others only a few (PS 08 Project 4 has 2).
  - Duplicate rows were kept (no victim ID), so about 75% of test rows have an identical twin in the training set. Accuracy is about 70.5% on those and 66.1% on new patterns, so the headline score is slightly optimistic.
  - 77 victims had no recorded Police Station ("Not available") and were grouped as Unknown.
- **What we would need before anyone could trust this in a real system:** verified case-level data with a victim ID and confirmed cause of death, a wider area and time range, a time-based split (train on early months, test on later ones), fairness checks across stations, review by human-rights and legal experts, and a rule that the model only assists research and never decides.

## 8. Key Insights
1. The model reaches **69.4% accuracy** and 0.78 ROC AUC, against a 52% baseline, so reporting patterns carry some signal but not enough for real decisions.
2. **Location does almost all the work.** A model using only City and Police Station scores 69.8%, as good as the full model, while the source flags and month alone reach only 64.2%.
3. The `Police` flag is useless for this target (police report about 77% of both kinds of killing), so it was not a leakage problem. `News` is the strongest source flag.
4. The model misses more police killings (77) than it falsely flags (65), and the missed ones are the more harmful mistake.
5. Keeping duplicate rows from the midterm makes the score a bit optimistic (70.5% on seen patterns vs 66.1% on new ones).


## 9. How to Run
1. Open `notebooks/Philippine_Drug_War_Casualties_Final_Festijo_Manalo.ipynb` in Google Colab.
2. Install dependencies from `requirements.txt` (`pip install -r requirements.txt`). Colab already has all of them.
3. Upload `data/cleaned_dataset.csv` when the notebook asks for it (or place it in `data/` next to `notebooks/`).
4. Run **Runtime → Run all**. The notebook follows the lecture layout: Part 1 Data Preprocessing, Part 2 Building and training, Part 3 Evaluating, then our extra checks (Part 4), new data points (Part 5) and conclusion (Part 6). The images are saved to `results/`.

## 📂 Folder Structure
```
Festijo_Manalo_Philippine_Drug_War_Casualties/
├── notebooks/Philippine_Drug_War_Casualties_Final_Festijo_Manalo.ipynb
├── data/cleaned_dataset.csv
├── results/ (metrics.png, confusion_matrix.png, roc_curve.png, coefficients.png)
├── README.md
├── requirements.txt
└── VIDEO_SCRIPT.md
```
