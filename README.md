# Movie Recommender System

A content-based movie recommender system built using **Python**, **Pandas**, **Scikit-learn**, and **Streamlit**.  
The system recommends movies similar to the selected one based on textual features like genres, keywords, cast, and crew.

## Features
- Content-based recommendation using cosine similarity
- Interactive web interface built with Streamlit
- Movie posters fetched using TMDB API
- Simple and beginner-friendly project structure

## Tech Stack
- Python
- Pandas
- Numpy
- Scikit-learn
- Streamlit
- TMDB API

## Project Structure
```
movie-recommender/
│
├── app.py # Streamlit application
├── movie_recommender_system.ipynb # Notebook for model building
├── movies.pkl # Movie metadata (generated locally)
├── movie_dict.pkl # Movie dictionary (generated locally)
├── similarity.pkl # Similarity matrix (generated locally)
├── requirements.txt # Project dependencies
├── .gitignore # Ignored large / unnecessary files
└── README.md
```
### Note
Large .pkl files are excluded from GitHub and must be generated locally.

## Setup Instructions
### 1.Clone the Repository
```
git clone https://github.com/<your-username>/Movie-Recommender-System.git
cd Movie-Recommender-System
```
### 2.Create and activate the virtual environment
```
venv\Scripts\activate   # Windows
```
### 3.Install Dependencies
```
pip install -r requirements.txt
```
### 4.Run the Application
```
streamlit run app.py
```

## TMDB API Setup
1.Create an account on https://www.themoviedb.org
2.Generate an API key
3.Replace your API key in app.py:
```
api_key = "YOUR_API_KEY"
```

## How it Works
- Movie metadata is vectorized using CountVectorizer
- Cosine similarity is used to find similar movies
- Top 5 similar movies are displayed along with posters
- The similarity in the movie is based on the content of the film

