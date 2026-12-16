# COVID-19 Data Explorer & AI Assistant

A multi-page Streamlit application for CST1510 Coursework Two featuring user authentication, SQLite database management, interactive data visualizations, and a chat assistant powered by Groq.

**Data:** COVID-19 dataset fetched via API (`disease.sh`) and stored locally in `DATA/app.db`.

## Run it

```bash
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |
| `tests/` | automated tests (`python -m pytest`) |