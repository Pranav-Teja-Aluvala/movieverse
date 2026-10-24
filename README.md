# MovieVerse

A terminal movie browser using Python, Rich and the OMDb API. Look up a title, read its details and save it to a local favorites list.

![MovieVerse demo](assets/demo.gif)

## Run

Requires Python 3, an internet connection and an OMDb API key.

```bash
git clone https://github.com/Pranav-Teja-Aluvala/movieverse.git
cd movieverse
python -m pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
OMDB_API_KEY=your_api_key_here
```

Then start the app from that same folder:

```bash
python main.py
```

## Features

- Movie details and plot summaries from OMDb.
- Favorites, search history and the five most recently viewed titles.
- A random pick from a built-in movie list.
- Suggestions selected by title, language or genre.

Recommendations use curated lookup tables in `src/recommender.py`; there is no trained model or personalized ranking. Favorites and history are stored in `data/` as JSON. The repository includes existing entries.

## Code map

`src/api.py` handles movie requests, `src/history.py` manages saved lists, and `src/ui.py` renders the terminal interface. `main.py` connects the menu actions.

The API client currently uses an HTTP endpoint. Moving it to HTTPS and adding API-response tests are useful next improvements.

