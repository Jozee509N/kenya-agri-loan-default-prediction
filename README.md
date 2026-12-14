# Cost-Optimized Logistic Regression for Kenya Agri-Loans

DSA3020 Week 4 lab exercise.

Predicts micro-loan defaults for smallholder maize farmers in Kitale using logistic regression, then picks the decision threshold that minimizes financial loss.

## Data

1,000 **simulated** farmers, generated inside the notebook (seed 42). These are not real farmer or M-Pesa records.

| Feature | Description |
|---|---|
| `farm_size_acres` | Farm size |
| `historical_yield_bags` | Historical yield |
| `mpesa_savings_score` | Savings consistency score (10 to 100) |

The target is `defaulted`. The data is split 70/30 into training and test sets.

## Cost matrix

| Error | Meaning | Cost (KES) |
|---|---|---|
| False positive | Predicted default, but the farmer would have repaid | 15,000 |
| False negative | Predicted repayment, but the farmer defaulted | 3,000 |

## Results (300 test farmers, 148 defaults)

| Threshold | False positives | False negatives | Total cost (KES) |
|---|---|---|---|
| 0.50 | 44 | 99 | 957,000 |
| 0.60 and above | 0 | 148 | 444,000 |

Accuracy at the 0.50 threshold is 52.3%.

The lowest cost among the tested thresholds comes from predicting that **no one** defaults. With these costs and this weak model, flagging farmers as likely defaulters does not pay off. This is a result about the exercise, not lending advice.

## Run it

```
pip install numpy pandas matplotlib scikit-learn notebook
jupyter notebook
```

Then open the notebook file, or upload it to Google Colab.
