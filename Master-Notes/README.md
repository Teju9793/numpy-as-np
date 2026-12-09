# AI/ML Master Notes

A revision library for Data Science and Machine Learning. Open a chapter when you forget something: each one explains the idea, shows a small example, and shows the real output.

| Section | Focus | Chapters |
|---|---|---:|
| [01 — NumPy](01-NumPy/README.md) | Arrays, numerical computing, broadcasting, linear algebra | 14 |
| [02 — Pandas](02-Pandas/README.md) | Tabular data, cleaning, transformation, feature engineering | 15 |
| [03 — Data Visualization](03-Data-Visualization/README.md) | Matplotlib, Seaborn, EDA, model plots | 13 |

## How to use these notes

1. Read the idea and trace the code.
2. Predict the output before looking at the **Output** block.
3. For graphs, say in one sentence what the plot tells you.
4. Re-run the code and change one thing to see what happens.

## ML rules worth remembering

Split data first. Fit scalers, encoders and imputers on the training data only. Apply the same fitted transformation to validation and test data.

*Outputs were generated with Python 3.12, NumPy 2.5, pandas 3.0, Matplotlib 3.11, seaborn 0.13 and scikit-learn 1.9. On older pandas (2.x) text columns show dtype `object` where these notes show `str`.*
