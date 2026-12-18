\# Movie Recommendation System



A Machine Learning-based movie recommendation application built using Python, FastAPI, Streamlit, and TF-IDF.



\## Project Overview



This project recommends movies using content-based filtering. It uses TF-IDF features and preprocessed movie data to identify similar movies.



\## Architecture



\- Frontend: Streamlit

\- Backend: FastAPI

\- Recommendation technique: TF-IDF and cosine similarity

\- Data processing: Pandas, NumPy

\- Machine Learning: Scikit-learn



\## Project Files



| File | Description |

|---|---|

| app.py | Streamlit frontend |

| main.py | FastAPI backend |

| Movie.ipynb | Jupyter Notebook |

| df.pkl | Processed movie dataset |

| indices.pkl | Movie index mapping |

| tfidf.pkl | TF-IDF vectorizer |

| tfidf\_matrix.pkl | TF-IDF feature matrix |

| requirements.txt | Python dependencies |



\## Installation



Clone the repository:



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

cd Movie-Recommendation-System

```



Install dependencies:



```bash

pip install -r requirements.txt

```



\## Run Backend



```bash

uvicorn main:app --reload

```



\## Run Frontend



```bash

streamlit run app.py

```



\## Technologies Used



Python, Pandas, NumPy, Scikit-learn, TF-IDF, FastAPI, Streamlit.

