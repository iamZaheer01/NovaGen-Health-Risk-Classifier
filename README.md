# NovaGen Health Risk Classification

Predicts whether a person is healthy or unhealthy from health and lifestyle data, using supervised machine learning.

## Approach
1. Explored 9,549 records with 22 features
2. Compared five models using 5-fold cross-validation
3. Tuned the best model with grid search
4. Evaluated it once on a held-out 20% test set

## Results
| Model (cross-validation) | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Random Forest | 0.937 | 0.940 | 0.979 |
| Gradient Boosting | 0.918 | 0.922 | 0.970 |
| Decision Tree | 0.892 | 0.897 | 0.892 |
| KNN | 0.868 | 0.874 | 0.927 |
| Logistic Regression | 0.818 | 0.828 | 0.889 |

**Tuned Random Forest on the test set:** 93.9% accuracy, 0.943 F1, 0.985 ROC-AUC

## Limitations
- The brief does not define the target, so 1 is assumed to mean unhealthy.
- Some values look unrealistic and were kept.
- The model has not been tested on data from another source.

## How to run
Open `Novagen_Project.ipynb` in Google Colab, upload `novagen_dataset.csv` from this repo to `/content`, then choose **Runtime → Run all**.

## Tools
Python, pandas, scikit-learn, Matplotlib, Seaborn

## License
The MIT license covers the code and write-up only. The dataset was provided as course material.
