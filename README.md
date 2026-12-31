# Employee Promotion Evaluation

Can last year's HR data show who is likely to be promoted? This notebook explores 54,808 employee records and compares three classification models.

![Demo](docs/demo.gif)

## Results

Each model learns from 37,104 employees and is tested on 9,276 it has never seen. Rows with missing values are left out.

| Model | Accuracy | ROC AUC | Promoted employees found | Right when it says "promoted" |
|---|---|---|---|---|
| *Always guess "not promoted"* | 91.34% | 0.500 | 0% | – |
| Decision tree | 88.89% | 0.697 | 46% | 38% |
| Random forest | 94.14% | 0.798 | 35% | 92% |
| **Logistic regression** | **94.30%** | **0.807** | 36% | 95% |

Only about 9% of employees were promoted, so accuracy looks high whatever the model does. Logistic regression is usually right when it picks someone, but it misses about two in three of the people who were promoted. Use it to support a decision, not to make one.

## Run it

```bash
git clone https://github.com/saipraveen-k/Employee_Promotion_Evaluation.git
cd Employee_Promotion_Evaluation
pip install -r requirements.txt
jupyter notebook Employee_Promotion_Evaluation.ipynb
```

## What is inside

| File | Contents |
|---|---|
| `Employee_Promotion_Evaluation.ipynb` | Data exploration, feature engineering, training and evaluation |
| `employee_promotion.csv`, `employee_promotion.xlsx` | The dataset, in two formats |
| `requirements.txt` | Python packages |

The data covers department, region, education, gender, recruitment channel, trainings, age, previous rating, length of service, awards and training score.

## Ideas for next steps

- Weight the classes so that the models find more of the promoted employees
- Tune the random forest with cross-validation
- Check whether the predictions treat genders and age groups fairly
