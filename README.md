# SMS Spam Detection using NLP

## Project Overview
This project focuses on building an intelligent SMS spam detection system using **Natural Language Processing (NLP)** and **Machine Learning**. It classifies incoming text messages as **Spam** or **Ham (Legitimate)** by analyzing their textual content and extracting meaningful features.

## Objective
The primary objective of this project is to automatically identify unwanted spam messages, helping users maintain a cleaner and safer messaging experience.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- NLTK

## Dataset
The model is trained using the **SMS Spam Collection Dataset** available on Kaggle.

Dataset:
https://www.kaggle.com/uciml/sms-spam-collection-dataset

## Exploratory Data Analysis (EDA)

The dataset was analyzed to understand its characteristics before model development.

- Checked for missing values and data consistency.
- Visualized the distribution of Spam and Ham messages.

## Feature Engineering

Several additional features were extracted from the SMS text to improve classification performance.

- Applied oversampling to address class imbalance.

![SpamVsHam](readme-resources/svh.png)

- Generated features such as:
  - Word Count
  - Presence of Currency Symbols
  - Presence of Numerical Values

![word_count](readme-resources/word_count.png)

![currency_numbers](readme-resources/currency_numbers.png)

## Text Preprocessing

The following preprocessing steps were performed before training the models:

- Removed special characters and unwanted symbols
- Converted text to lowercase
- Tokenized messages into individual words
- Removed stopwords
- Applied lemmatization
- Reconstructed cleaned sentences
- Built a processed text corpus for feature extraction

## Model Training and Evaluation

The performance of multiple machine learning algorithms was evaluated using the **F1-Score** through cross-validation.

| Model | F1-Score |
|--------|---------:|
| Multinomial Naive Bayes | 0.943 |
| Decision Tree | 0.980 |
| Random Forest | **0.994** |
| Voting Classifier | 0.980 |

The confusion matrix below illustrates the classification performance of the best-performing model.

![matrix](readme-resources/cm.png)

> **Note:** All reported evaluation scores were obtained using cross-validation.

## Prediction

After training, the model can classify any new SMS message as either **Spam** or **Ham**.

![Prediction](readme-resources/prediction.PNG)

## Future Enhancements

- Compare additional machine learning models.
- Deploy the model using Streamlit or Flask.
- Add real-time SMS prediction through a web interface.
- Improve preprocessing with advanced NLP techniques.
- Optimize performance using hyperparameter tuning.
