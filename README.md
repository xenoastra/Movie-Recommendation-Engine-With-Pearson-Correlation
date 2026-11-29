# Movie Recommendation Engine with Pearson Correlation

A Python-based movie recommendation system that provides personalized movie suggestions using collaborative filtering techniques. The project analyzes user rating patterns and identifies similar users through Pearson Correlation to generate recommendations tailored to individual preferences.

## How it works

### New Users

For users without rating history, click "no" to make a new account:

<img width="485" height="170" alt="image" src="https://github.com/user-attachments/assets/9deb44a7-1593-471b-aee3-84753d3ff80d" />

Then you will be prompted to log in with your credentials:

<img width="468" height="232" alt="image" src="https://github.com/user-attachments/assets/04b3dae2-78f7-4f85-9596-5fe26acbc57e" />

Your user id and password will be stored into the users and user_data json files

As a new user, the system can't recommend movies for you until you rate a few movies. You will have to start off by typing 'display' to display movies based on certain genre keywords e.g: action

<img width="691" height="854" alt="image" src="https://github.com/user-attachments/assets/f079f7a3-5711-46bf-9b58-64dee59ee831" />

### Existing Users

If you already have an account, login with your credentials e.g: 123/123
You will see two more options, update to rate a movie and delete to delete a rating

<img width="691" height="854" alt="Screenshot 2026-11-29 001623" src="https://github.com/user-attachments/assets/8aa0bffa-7b12-42ec-9999-21f8d99fbc15" />

### Updating Ratings
You can update your rating for any movie you have rated. Your changes will be saved to user_data.json

<img width="646" height="300" alt="image" src="https://github.com/user-attachments/assets/222bc7e7-933f-4649-9ca9-55aefa2f0cd2" />

### Deleting Ratings
You can delete any ratings you have previously entered by typing "delete" and then entering the movie name. Your Entry will be deleted from user_data.json

<img width="850" height="281" alt="image" src="https://github.com/user-attachments/assets/f79bd7d3-6240-4e35-b57e-6c696a8711b9" />

### Get Recommended new Movies
Typing 'recommend' into the menu will allow the engine to recommend you a movie based on the other movies you have rated and predict what you would rate it

<img width="1715" height="263" alt="image" src="https://github.com/user-attachments/assets/2b8334b0-910a-4134-9e26-f32df9d1333b" />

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
- Improve the similarity of movies recommended to the user and fix bug related to predicted ratings
- Database integration (PostgreSQL/MySQL)
- Web application interface
- User profile analytics


