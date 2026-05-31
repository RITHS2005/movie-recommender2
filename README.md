# Movie Recommender System

A content-based movie recommendation system built using Python, Machine Learning, and Streamlit. The application recommends movies similar to a selected movie based on features such as genres, keywords, cast, crew, and movie overview.

## Features

* Movie recommendation based on content similarity
* Interactive web interface using Streamlit
* Fast recommendations using precomputed similarity scores
* Simple and user-friendly design
* Built with popular Python libraries such as Pandas, NumPy, and Scikit-learn

## Project Structure

```text
movie_recommender/
│
├── app.py                  # Streamlit application
├── ML_p1.ipynb             # Model development and preprocessing notebook
├── movies.pkl              # Processed movie dataset
├── movies_dict.pkl         # Movie dictionary
├── similarity.pkl          # Similarity matrix
├── requirements.txt        # Project dependencies
├── .gitignore
└── README.md
```

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* Pickle

## Dataset

The project uses the TMDB 5000 Movies Dataset, which contains information about movies, including:

* Title
* Genres
* Keywords
* Cast
* Crew
* Overview

## How It Works

1. Data is cleaned and preprocessed.
2. Relevant features are combined into tags.
3. Text data is converted into numerical vectors using CountVectorizer.
4. Cosine similarity is calculated between movies.
5. The similarity matrix is stored and used to generate recommendations.

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd movie_recommender
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the virtual environment:

Windows:

```bash
venv\Scripts\activate
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Future Improvements

* Add movie posters and metadata from TMDB API
* Deploy on Streamlit Cloud
* Hybrid recommendation system
* User authentication and personalized recommendations

## Author

Rithesh

## License

This project is intended for educational and learning purposes.
