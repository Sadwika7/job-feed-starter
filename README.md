# Job Feed Starter

A Python-based backend job search API built as part of an engineering assignment.

## Features

- Identifies fresher-friendly job opportunities.
- Normalizes city names and handles common city aliases.
- Removes duplicate job listings.
- Searches jobs by city and job title.
- Supports fresher-only filtering.
- Sorts job listings by posting date, newest first.
- Provides job results through a Flask REST API in JSON format.

## Technologies Used

- Python
- Flask
- Pytest

## Project Structure

- `app.py` – Flask application and API endpoint.
- `jobfeed/feed.py` – Job cleaning, filtering, and search functions.
- `data/jobs.json` – Job listing data.
- `tests/` – Project test cases.
- `NOTES.md` – Summary of changes.

## Installation

Install the required packages:

```bash
pip install flask pytest
```

## Run Tests

```bash
python -m pytest -q
```

## Run the API

```bash
python app.py
```

The server runs at:

`http://127.0.0.1:5000`

## API Usage

Get fresher-friendly jobs:

`GET /jobs`

Search by city:

`GET /jobs?city=Pune`

Search by job title:

`GET /jobs?q=analyst`

Search by city and job title:

`GET /jobs?city=Pune&q=analyst`

The API returns matching job listings in JSON format.