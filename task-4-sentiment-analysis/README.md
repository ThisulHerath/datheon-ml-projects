# Task 4: Review Sentiment Classification

An NLP classification project that predicts whether a product or movie review expresses **positive** or **negative** sentiment. The notebook compares Multinomial Naive Bayes and Logistic Regression using TF-IDF features.

## Objective

Transform review text into numeric features and train models to classify review polarity. The notebook also provides a `predict_sentiment()` helper for trying custom review text.

## Data

The task-provided Datheon CSV contains **10 example reviews**, including one neutral review. It is retained as a small sample, but is too small for a meaningful train/test benchmark.

For model training and evaluation, the notebook uses the Amazon product and IMDb movie portions of the [UCI Sentiment Labelled Sentences dataset](https://archive.ics.uci.edu/dataset/331/sentiment%2Blabelled%2Bsentencese). The downloaded archive provided **1,748 rows** across those two sources: 1,000 Amazon sentences and 748 IMDb sentences. Yelp reviews are excluded to keep the benchmark to product and movie reviews. The notebook downloads the UCI archive and saves the resulting data under `data/uci_sentiment_reviews.csv`.

## Workflow

1. Inspect the provided sample and identify the positive, negative, and neutral labels.
2. For the binary benchmark, use the positive/negative UCI labels and exclude Yelp rows.
3. Lowercase text, remove HTML and punctuation, remove English stopwords while retaining negations such as `not`, and lemmatize words with NLTK.
4. Make a stratified 80/20 train/test split.
5. Convert text into TF-IDF features with a maximum vocabulary size of 5,000. The vectorizer is part of each model pipeline and is fitted on training text only.
6. Train and compare Multinomial Naive Bayes and Logistic Regression.
7. Report accuracy, positive-class precision, recall and F1-score; plot confusion matrices; and try custom inputs with `predict_sentiment()`.

## Test-set results

| Model | Accuracy | Positive precision | Positive recall | Positive F1 |
|---|---:|---:|---:|---:|
| Multinomial Naive Bayes | 0.823 | 0.804 | 0.859 | 0.831 |
| Logistic Regression | 0.831 | 0.821 | 0.853 | 0.837 |

Logistic Regression had slightly higher accuracy and F1 on this test split. Naive Bayes had slightly higher positive-class recall. Their confusion matrices show similar error patterns. The results are specific to this dataset and one stratified split; they do not guarantee the same performance on other review sources.

## Interactive prediction

The notebook's `predict_sentiment()` function accepts a review string and returns a positive or negative prediction plus the model's probability for that label. The probability is a model score, not a guarantee. Since the trained model is binary, neutral text is also assigned either positive or negative.

## Run the notebook

From the repository root, install the project dependencies and open [`sentiment_analysis.ipynb`](sentiment_analysis.ipynb) with the `.venv` kernel selected. Run cells from top to bottom. The notebook needs internet access to download the UCI archive and NLTK language resources.

UCI data citation: Kotzias et al. (2015), [Sentiment Labelled Sentences](https://doi.org/10.24432/C57604), UCI Machine Learning Repository, CC BY 4.0.
