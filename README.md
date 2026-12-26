<img src="https://tessaayv79.github.io/assets/art/safeplayai.svg" width="100%" alt="Chat messages with one flagged as a scam.">

# SafePlayAI: Scam Message Detection

[Project brief (PDF)](https://tessaayv79.github.io/briefs/safeplayai.pdf) · [Portfolio](https://tessaayv79.github.io)

**Exploratory analysis and model comparison for detecting phishing and scam messages in gaming chats.**

> This repository contains my own data analysis and modelling notebooks for SafePlayAI.

## Notebooks

| File | Content |
|---|---|
| `eda.ipynb` | Class balance, missing data, outliers, message length and links, chi-square feature analysis |
| `model_comparison.ipynb` | Five classifiers trained on TF-IDF text and engineered features |

## Results

Test set of 400 messages from a dataset of 2,000. Precision, recall and F1 are macro averages.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Linear SVM | 0.960 | 0.934 | 0.895 | 0.913 | 0.944 |
| Random Forest | 0.943 | 0.909 | 0.839 | 0.870 | 0.964 |
| Logistic Regression | 0.943 | 0.917 | 0.832 | 0.867 | 0.957 |
| Gradient Boosting | 0.940 | 0.894 | 0.846 | 0.867 | 0.963 |
| Multinomial Naive Bayes | 0.940 | 0.954 | 0.793 | 0.850 | 0.891 |

Linear SVM has the best accuracy and F1. Random Forest has the best ROC-AUC. The notebook text names
Logistic Regression as the baseline to continue with because it is simple and fast, not because it scored highest.

## Data

The notebooks use the public `wangyuancheng/discord-phishing-scam` dataset from Hugging Face.
Download it separately. It is not redistributed here because it contains real chat messages.

## Getting started

```bash
git clone https://github.com/TessaAyv79/safeplayai-capstone-ml.git
cd safeplayai-capstone-ml
pip install pandas numpy matplotlib scikit-learn joblib jupyter
jupyter notebook
```

## Limitations

- The dataset is small and imbalanced, so results may not carry over to other platforms or languages.
- Models were compared on a single train/test split.

## Author

**Tessa Nejla Ayvazoglu** · Waterloo, ON
[LinkedIn](https://linkedin.com/in/tessa-nejla-ayvazoglu) · [GitHub](https://github.com/TessaAyv79)
