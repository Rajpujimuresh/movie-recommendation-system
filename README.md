# 🎬 Movie Recommendation System

A menu-driven Python program that recommends movies by genre, and lets users add, edit, delete, and search movies in a persistent collection.

## Features

1. Genre-based random movie recommendations
2. Add new movies (with new-genre confirmation to catch typos)
3. Search movies (partial, case-insensitive match)
4. View all genres
5. View all movies in a specific genre
6. Delete a movie
7. Edit / rename a movie
8. JSON-based data persistence between runs

## How to Run

```bash
python3 movie_recommendation_system.py
```

No external libraries are required — only Python's standard library (**json, os, random**).

## Design Choices

### Dictionary for storage
Movies are stored as `{"Genre": ["Movie1", "Movie2", ...]}`. A dictionary gives O(1) lookup by genre, and each genre's list can be sorted, searched, or sampled independently.

### JSON for persistence
`movies_data.json` is created automatically on first run and updated any time a movie is added, edited, or deleted, so the collection survives between program sessions.

### random.sample() for recommendations
Used instead of repeated `random.choice()` calls because `sample()` guarantees no duplicate movies within a single recommendation batch, and the requested count is automatically capped at however many movies exist in that genre.

### Genre normalization
All genre input is run through `.strip().title()` so that "comedy", " Comedy ", and "COMEDY" are all treated as the same genre — this avoids the collection silently splitting into duplicate categories.

### New-genre confirmation
Adding a movie under a genre that doesn't exist yet prompts a y/n confirmation. This is a lightweight safeguard against accidental new genres caused by typos (e.g. "Actoin" instead of "Action").

## File Structures

```
movie_recommendation_system.py   # Main program
movies_data.json                 # Auto-generated on first run (saved data)
README.md                        # This file
```

## Possible Future Extensions

- Movie ratings and sorting recommendations by rating
- Multiple genre tags per movie
- Export/import the collection as CSV
- A GUI (e.g. with Tkinter) instead of a text menu
