# AI-Powered Movie Recommendation System

## Overview
The AI-Powered Movie Recommendation System is a machine learning application that suggests movies to users based on their preferences. Utilizing natural language processing (NLP) and content-based filtering, the system analyzes movie metadata to find and recommend highly similar films, delivering a seamless and personalized user experience.

## Features
- Content-Based Filtering (Cosine Similarity)
- Personalized Top 5 Movie Recommendations
- Real-Time Movie Poster Fetching via TMDB API
- Interactive & Responsive Web Interface
- Fast and Optimized Search Functionality
- Machine Learning Model Serialization

## Technologies Used
- Python
- Pandas & NumPy (Data Manipulation)
- Scikit-Learn (Machine Learning & Vectorization)
- Streamlit (Web Application Framework)
- TMDB API (Application Programming Interface)
- Pickle (Model Serialization)

## Working
1. **Data Preprocessing:** Load movie datasets (tags, cast, crew, genres) and clean the data.
2. **Feature Extraction:** Combine relevant textual features and apply text vectorization (e.g., Bag of Words / TF-IDF).
3. **Similarity Calculation:** Compute Cosine Similarity to determine the mathematical distance between different movies.
4. **User Input:** The user selects a movie from the web dashboard dropdown menu.
5. **Recommendation Generation:** The system matches the input against the similarity matrix to find the top 5 closest matches.
6. **API Fetching:** The system calls the TMDB API to retrieve official, high-quality posters for the recommended movies.
7. **Display:** Recommendations and posters are dynamically rendered on the UI.

## Project Structure
```text
movie-recommendation/
│
├── dataset/
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
├── models/
│   ├── similarity.pkl
│   └── movie_dict.pkl
├── app.py
├── recommender.py
├── requirements.txt
└── README.md
