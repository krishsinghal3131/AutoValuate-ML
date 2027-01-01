# AutoValuate ML

A supervised-learning exercise for estimating used-car selling prices with Linear Regression and Lasso Regression.

## Implemented workflow
- Loads a local used-car CSV dataset.
- Encodes fuel type, seller type and transmission.
- Separates features and selling-price target.
- Uses a reproducible train/test split.
- Fits Linear Regression and Lasso Regression.
- Reports train and test R-squared and plots actual versus predicted values.

## Setup

Python 3.10+ is recommended.

```bash
git clone https://github.com/krishsinghal3131/AutoValuate-ML.git
cd AutoValuate-ML
python -m venv .venv
python -m pip install -r requirements.txt
```

Place the permitted dataset file `car data.csv` in the project root, then run:

```bash
python train.py
```

## Repository structure

```text
train.py          Training and evaluation script
requirements.txt  Python dependencies
```

## Validation and limitations
GitHub Actions checks Python syntax only. The dataset is not included, so model training and reported metrics cannot be reproduced from this repository alone. No performance score is claimed here. Before reporting metrics, document the dataset source, usage permission, feature schema, split strategy and baseline comparison.

## License
No license file is currently present.
