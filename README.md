# JARVIS voice assistant

A Python desktop experiment using speech recognition, text-to-speech and browser commands. [main.py](main.py) listens for “Jarvis” and handles follow-up requests such as “open Google”. [client.py](client.py) isolates the model request.

## Setup

Use a fresh virtual environment with microphone access and an audio backend for PyAudio. Install packages with `python -m pip install -r requirements.txt`. Set `NEWS_API_KEY` and `GEMINI_API_KEY` in your shell before running `python main.py`.

Audio recognition uses an external service. Use test phrases you are comfortable sharing. The model call references a specific Gemini version, so check the configured model before relying on that feature.
