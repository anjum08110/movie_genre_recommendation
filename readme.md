# Movie Plot Genre Classifier + Similarity Explorer

This NLP project uses machine learning and text similarity techniques to:
- Predict the genres of a movie based on its plot
- Recommend semantically similar movies

It combines classification, information retrieval, and NLP enrichment using tools like spaCy, scikit-learn, TF-IDF, and Levenshtein distance — all within an interactive Jupyter notebook pipeline.

## Key Features

- Multi-label genre prediction using LogisticRegression with OneVsRestClassifier  
- Text preprocessing using spaCy (lemmatization, stopword removal)  
- TF-IDF vectorization with 1-gram and 2-gram features  
- Cosine similarity for semantically similar movie recommendation  
- Levenshtein distance for fuzzy string matching (typos & near-duplicates)  
- Named Entity Recognition (NER) with spaCy for contextual enrichment  
- Fully modular and interactive Jupyter notebooks

## Project Structure

# Movie Plot Genre Classifier + Similarity Explorer

This NLP project uses machine learning and text similarity techniques to:
- Predict the genres of a movie based on its plot
- Recommend semantically similar movies

It combines classification, information retrieval, and NLP enrichment using tools like spaCy, scikit-learn, TF-IDF, and Levenshtein distance — all within an interactive Jupyter notebook pipeline.

## Key Features

- Multi-label genre prediction using LogisticRegression with OneVsRestClassifier  
- Text preprocessing using spaCy (lemmatization, stopword removal)  
- TF-IDF vectorization with 1-gram and 2-gram features  
- Cosine similarity for semantically similar movie recommendation  
- Levenshtein distance for fuzzy string matching (typos & near-duplicates)  
- Named Entity Recognition (NER) with spaCy for contextual enrichment  
- Fully modular and interactive Jupyter notebooks

## Project Structure

movie-genre-classifier/
├── data/
│ └── movies_metadata.csv
├── notebooks/
│ ├── 01_preprocessing.ipynb
│ ├── 02_vectorization.ipynb
│ ├── 03_classification.ipynb
│ ├── 04_similarity.ipynb
│ ├── 05_ner_visualization.ipynb
│ └── 06_predict_recommend.ipynb
├── models/
│ ├── tfidf_vectorizer.pkl
│ └── genre_classifier.pkl
├── outputs/
│ ├── sample_predictions.csv
│ └── screenshots/
├── requirements.txt
└── README.md


### Run the Project

Open and execute the notebooks in order (01 → 06) using Jupyter or VSCode.

## Sample Prediction

Input Plot:  
"A boy discovers he’s a wizard and attends a magical school."

Predicted Genres:  
['Fantasy', 'Adventure']

Recommended Movies:  
Harry Potter series, Percy Jackson

## Tools & Libraries

- spaCy — NLP preprocessing, lemmatization, and NER  
- scikit-learn — TF-IDF, classification, and cosine similarity  
- python-Levenshtein — for fuzzy matching  
- pandas — data handling  
- wordcloud — optional visualization

## Model Overview

- Multi-label Logistic Regression classifier  
- OneVsRest strategy for predicting multiple genres  
- TF-IDF features: top 5000 1-grams and 2-grams  
- Evaluation metrics: Precision, Recall, F1-score

## Future Improvements

- Replace TF-IDF with contextual embeddings (e.g., BERT)  
- Add web interface using Streamlit or Gradio  
- Improve fallback logic using NER-linked genre expansion  
- Add visualization dashboard for genre distribution

