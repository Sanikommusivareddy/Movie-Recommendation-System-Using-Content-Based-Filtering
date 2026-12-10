# Movie-Recommendation-System-Using-Content-Based-Filtering
Developed a movie recommendation web application using Python, Machine Learning, and Streamlit. Implemented content-based filtering with CountVectorizer and Cosine Similarity to recommend the top 5 movies based on genres, keywords, cast, director, and movie descriptions. Used Pandas and NumPy for data preprocessing and Streamlit. 

Technologies:
Python – Programming
Machine Learning – Recommendation algorithm
Pandas & NumPy – Data processing
Scikit-learn – CountVectorizer and Cosine Similarity
Streamlit – Web application
GitHub – Project hosting

How it works:
User opens the movie recommendation website.
Selects a movie.
System analyzes its genre, keywords, cast and description.
Machine learning calculates similarity between movies.
System recommends the top 5 similar movies.

Install Python libraries

Open VS Code terminal inside your project folder.
First, install Python if it isn't already installed. Then run:
python -m venv venv

Activate the environment on Windows:

venv\Scripts\activate

Create requirements.txt:

streamlit
pandas
numpy
scikit-learn

Install dependencies:

pip install -r requirements.txt
