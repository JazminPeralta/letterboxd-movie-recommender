# letterboxd-movie-recommender
A Python-based personalized movie recommendation system that analyzes Letterboxd viewing histories and uses OpenAI and TMDB movie metadata to generate the user's top 3 movie recommendations.
# Letterboxd Movie Recommender

A personalized movie recommendation system that analyzes a user's Letterboxd history to suggest their top 3 movies.

## Table of Contents

1. [How It Works](#how-it-works)
2. [Requirements](#requirements)
3. [Setup Instructions](#setup-instructions)
4. [Testing](#testing)
5. [Project Files](#project-files)
6. [Data Source](#data-source)

## How It Works

The program collects a user's watched movies, ratings, and likes from their Letterboxd RSS feed. OpenAI retrieves additional movie information, which is then analyzed to identify preferences across genres, actors, directors, release decades, languages, and runtimes.

The system compares these preferences against a movie catalog collected from TMDB and calculates recommendation scores to generate the top 3 results.

## Requirements

Before running the program, you will need:

- Python 3
- A Letterboxd account (or another public Letterboxd member's username)
- An OpenAI API key
- The `movie_catalog.csv` file included with this project

## Setup Instructions

1. Download or clone this repository.
2. Download the `movie_catalog.csv` file from this repository.
3. Place `movie_catalog.csv` in the **same folder as the main application notebook**.
4. Install the required Python libraries:

   ```bash
   pip install selenium pandas python-dotenv openai
   ```

5. Create a `.env` file in the same folder and add your OpenAI API key:

   ```text
   OPENAI_API_KEY=your_api_key_here
   ```

6. Make sure Google Chrome and ChromeDriver are available.
7. Open and run the main Jupyter Notebook.
8. Enter a Letterboxd username when prompted.

## Testing

You do not need your own Letterboxd account to test the program. You can use **Karsten**, a popular Letterboxd member, or choose another public member from:

https://letterboxd.com/members/

## Project Files

- `Letterboxd_Movie_Recommender.ipynb` - Main recommendation program.
- `movie_catalog.csv` - Movie catalog used to generate recommendations.
- `README.md` - Project instructions and documentation.

## Data Source

Movie metadata was collected from [TMDB (The Movie Database)](https://www.themoviedb.org/). User viewing history is collected from publicly accessible Letterboxd RSS feeds.

This project is for educational purposes.
