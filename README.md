# Content-Based Movie & Show Recommendation Engine

A real-world, interactive recommendation system built using **Python**, **Pandas**, **Scikit-Learn** (`TfidfVectorizer` and `cosine_similarity`), and **Gradio** for a live web search interface. It uses a public Netflix catalog dataset to recommend similar movies and TV shows along with their cast, director, release year, genre, and summary.

## Features
- **Interactive Search UI:** Built with `Gradio` so users can search any movie or TV show title directly.
- **Rich Metadata Display:** Shows the selected title's type, genre, director, cast, release year, and summary.
- **Top-5 Recommendations:** Computes similarity scores using TF-IDF vectors and Cosine Similarity to return the closest matching titles.

## Files Included
- `movie_recommendation_ui.ipynb` — Google Colab notebook containing data loading, TF-IDF vectorization, similarity scoring, and the Gradio UI.
- `recommendation_ui.png` — Screenshot of the working interactive search interface.

## Interface Preview
![Recommendation Engine UI](recommendation_ui.png)
