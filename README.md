# Twitter Sentiment Analysis

This project performs sentiment analysis on Twitter data using machine learning models. It includes data preprocessing, feature extraction with TF-IDF, and classification using Logistic Regression and Naive Bayes.

## Features

- Data cleaning and preprocessing of tweets
- Sentiment classification using multiple models
- Model comparison and evaluation
- Prediction function for new tweets

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Twitter_sentiment_analysis.git
   cd Twitter_sentiment_analysis
   ```

2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Open the `sentiment_analysis.ipynb` notebook in Jupyter.
2. Run the cells to train the models and evaluate performance.
3. Use the `predict_sentiment` or `predict_sentiment_nb` functions to classify new tweets.

## Data
The data is sourced from Kaggle: [Twitter Sentiment Analysis](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)
The project uses two CSV files:
- `twitter_training.csv`: Training data
- `twitter_validation.csv`: Validation data

## Dependencies

- textblob
- pandas
- scikit-learn
- matplotlib

## Models and Comparison

The project implements two machine learning models for sentiment classification:

- **Logistic Regression**: A linear model for binary classification.
- **Naive Bayes (MultinomialNB)**: A probabilistic classifier based on Bayes' theorem with multinomial distribution.

Both models use TF-IDF vectorization (with max_features=5000) for feature extraction from the cleaned tweets.

### Model Comparison

The models are evaluated on the validation set using accuracy score. The notebook generates a bar chart comparing their accuracies.

Example accuracies (actual values may vary; run the notebook for precise results):
- Logistic Regression: Approximately 80%
- Naive Bayes: Approximately 70%

The bar chart (generated in the notebook) visualizes this comparison, showing Logistic Regression typically performing slightly better on this dataset.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
