# 🎬 Movie Recommendation System

A content-based Movie Recommendation System built using Python, Machine Learning, FastAPI, and Streamlit. The application helps users discover movies through movie search, details, and personalized recommendations.

## 🚀 Project Overview

This project uses Natural Language Processing (NLP) techniques and TF-IDF vectorization to identify movies with similar content.

It combines a Streamlit frontend with a FastAPI backend to provide an interactive movie discovery experience.

## ✨ Features

- **Movie Search:** Search for movies by title.
- **Trending Movies:** Explore trending movie collections.
- **Movie Details:** View movie posters, release dates, and descriptions.
- **Similar Movie Recommendations:** Discover movies using TF-IDF-based content similarity.
- **Genre-Based Recommendations:** Explore movies based on genre.
- **Interactive Interface:** Navigate through movies using Streamlit.

## 🧠 Recommendation Approach

The recommendation system uses:

1. Movie data preprocessing.
2. TF-IDF vectorization to represent movie content.
3. Cosine similarity to measure similarity between movie feature vectors.
4. Movie index mapping to retrieve relevant recommendations.

## 🏗️ System Architecture

- **Frontend:** Streamlit
- **Backend:** FastAPI
- **Recommendation Technique:** Content-Based Filtering
- **Feature Extraction:** TF-IDF
- **Similarity Measure:** Cosine Similarity
- **Data Processing:** Pandas and NumPy
- **Machine Learning:** Scikit-learn
- **Movie Posters and Metadata:** TMDB API integration

## 📁 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── main.py
├── Movie.ipynb
├── requirements.txt
├── df.pkl
├── indices.pkl
├── tfidf.pkl
├── tfidf_matrix.pkl
├── README.md
└── .gitignore
```

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF
- Cosine Similarity
- FastAPI
- Streamlit
- Requests
- TMDB API

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ahasantheofficial25/Movie-Recommendation-System.git
cd Movie-Recommendation-System
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## ▶️ Running the Application

The Streamlit frontend is configured to communicate with the hosted FastAPI backend.

Start the frontend:

```bash
streamlit run app.py
```

Open the local Streamlit URL shown in your terminal.

### Running the backend locally

In a separate terminal, start the FastAPI server:

```bash
uvicorn main:app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

For local frontend-backend integration, configure the frontend API address to `http://127.0.0.1:8000` in `app.py`.

## 📌 Project Files

| File | Description |
|---|---|
| `app.py` | Streamlit frontend |
| `main.py` | FastAPI backend and recommendation logic |
| `Movie.ipynb` | Jupyter Notebook |
| `df.pkl` | Preprocessed movie DataFrame |
| `indices.pkl` | Movie index mapping |
| `tfidf.pkl` | Saved TF-IDF vectorizer |
| `tfidf_matrix.pkl` | TF-IDF feature matrix |
| `requirements.txt` | Python dependencies |

## 🔮 Future Improvements

- Add user ratings and feedback.
- Improve recommendation personalization.
- Add filters for release year and genre.
- Improve deployment and configuration management.

## 👨‍💻 Author

**Ahasan**

GitHub: [Ahasantheofficial25](https://github.com/Ahasantheofficial25)