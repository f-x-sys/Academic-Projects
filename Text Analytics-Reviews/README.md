# Executive Summary

**Objectives**
- Analyzes Commerce's reviews and determine how effectively **text-based sentiment methods classify customer sentiment**.
- Compares a **rule-based approach (VADER)** with a **supervised machine learning approach (KNN)**.
- Evaluates how modeling and hyperparameter choices affect classification performance.

**Process & Methods**
- **Data Preparation:** Loaded review text and star ratings, validated missing values, and converted ratings into sentiment labels.
- **Text Preprocessing:** Prepared review text for machine learning while considering stopwords, negations, emojis, and text cleaning.
- **VADER:** Applied lexicon-based sentiment analysis to generate sentiment scores and classifications.
- **TF-IDF:** Converted cleaned review text into numerical features for machine learning.
- **KNN:** Trained a K-Nearest Neighbors classifier using TF-IDF features and evaluated predictions on an unseen test set.
- **Evaluation:** Used confusion matrices, accuracy, precision, recall, F1-score, and classification reports.
- **Comparison:** Compared VADER and KNN using the same sentiment classification objective.
- **Hyperparameter Tuning:** Tested alternative values of **K**, TF-IDF `max_features`, and KNN distance metrics to assess their effect on model performance.