# Archery Analytics

A dashboard for exploring Olympic archery from 1900 to 2016, built with pandas, SQLite, Streamlit and Plotly.

## What's in it

- **World Medal Map:** medals by country
- **Head-to-Head:** compare two athletes' medals and Olympic appearances
- **Tournament Browser:** every Games that included archery, with its events, medalists and participation

## Run it

```bash
pip install -r requirements.txt
python main.py all
```

`python main.py fetch` only builds the database, and `python main.py dashboard` only opens the dashboard.

## How it works

`fetcher.py` downloads a [public Olympic history dataset](https://github.com/rgriff23/Olympic_history), keeps the archery rows, and builds four SQLite tables: 2,334 event entries, 1,113 athletes, 16 Games and 25 countries' medal totals. The dashboard reads from that database.

## Limits

The data ends with the 2016 Games and covers the Olympics only, not World Archery championships or World Cups.
