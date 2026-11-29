# Movie Recommendation Engine with Pearson Correlation

A Python-based movie recommendation system that provides personalized movie suggestions using collaborative filtering techniques. The project analyzes user rating patterns and identifies similar users through Pearson Correlation to generate recommendations tailored to individual preferences.



## Features

- **User Authentication** (`login.py`)  
  Registration, login, and account management.

- **Movie Search & Discovery** (`library.py`)  
  Search movies by title using keyword matching.

- **Rating Management** (`library.py`)  
  View, update, and delete movie ratings.

- **Recommendation Engine** (`recommender.py`)  
  Generate personalized recommendations using collaborative filtering.

- **Similarity Analysis** (`recommender.py`)  
  Measure user preference similarity with Pearson Correlation.

- **Cold-Start Recommendations** (`recommender.py`)  
  Recommend popular movies based on selected genres for new users.

- **Data Storage** (`login.py`, `library.py`, `recommender.py`)  
  Manage movie, user, and rating data through CSV and JSON files.

## Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/moviematch.git
```

2. Navigate to the project folder:

```bash
cd moviematch
```

3. Install dependencies:

```bash
pip install pandas numpy
```

## Running the Application

```bash
python login.py
```

## Recommendation Method

This project uses a user-based collaborative filtering approach:

- User similarity is measured using Pearson Correlation.
- Positive correlations are used to identify similar users.
- Predicted movie ratings are calculated using weighted averages of ratings from similar users.
- Recommendations are ranked according to predicted scores.

## Future Improvements

- Content-based recommendation system
- Hybrid recommendation approach
- Recommendation accuracy evaluation metrics
- Database integration (PostgreSQL/MySQL)
- Web application interface
- User profile analytics
- Machine learning models for rating prediction

