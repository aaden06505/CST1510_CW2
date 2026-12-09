# CST1510_CW2
# GitHub Repository Analytics Dashboard

This application allows users to explore and analyse GitHub repository data through an interactive dashboard. Users can register, log in, search, manage records and ask an AI assistant questions about the dataset.

**Data source:** https://api.github.com/orgs/python/repos

## Run the application

```bash
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

## AI assistant

Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and add your OpenAI API key.

Never upload your private API key to GitHub.

## Project structure

| File | Purpose |
|---|---|
| fetch_data.py | Retrieves GitHub API data |
| load_data.py | Loads data into SQLite |
| main.py | Login and registration |
| pages/ | Data, Dashboard, Manage and Ask AI |
| app_model/ | Database, authentication and AI functions |
| tests/ | Automated project tests |
| requirements.txt | Required Python libraries |

## Testing

Run the automated tests using:

```bash
python -m pytest tests -v
```

All 12 automated tests passed during development.