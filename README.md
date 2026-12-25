# Which columns carry no information? Cleaning the oil-spill data

**937 dark patches on satellite radar images of the sea, 41 of them oil slicks, 48 numbers for each and no column names. Basic checks find what is wrong with the columns, and a model shows what the cleaning is worth.**

![Left: number of distinct values per column, one column is constant and nine have fewer than ten values. Right: average precision of a random forest with four sets of columns, all between 0.56 and 0.60.](images/oil-spill-columns.png)

## What it shows

- **One column never changes** and can go. Nine more take fewer than ten values; they are probably categories or flags, so few distinct values alone are no reason to drop them.
- **No missing values, no repeated rows.**
- **A raw variance threshold is a trap.** It depends on the unit of the column: a threshold of 0.5 drops 17 varying columns, 11 of them with more than 50 distinct values. Scale the columns first, then compare.
- **The model hardly notices.** A random forest reaches an average precision of 0.57 with all columns (guessing: 0.04) and between 0.56 and 0.60 after cleaning. All differences are within the noise of the folds. Here cleaning buys simplicity, not accuracy.

The code is in [Data-Cleaning.ipynb](Data-Cleaning.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

- Data: M. Kubat, R. Holte and S. Matwin (1998), *Machine Learning for the Detection of Oil Spills in Satellite Radar Images*, Machine Learning 30, 195–215.
- The first steps follow Jason Brownlee's tutorial [How to Perform Data Cleaning for Machine Learning with Python](https://machinelearningmastery.com/basic-data-cleaning-for-machine-learning/).
