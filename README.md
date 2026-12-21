<div align="center">

# COVID-19 Data App

**Explore, charts and manage COVID-19 statistics for 231 countries.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

[Demo Video](https://link-to-video) 

<img src="docs/screenshot-dashboard.png" alt="Dashboard screenshot" width="800">

</div>

---

## About
A streamlit web app where a user register, logs in, then explores a table of COVID-19 statistices, charts it, and add, edits or deletes rows. It is built for the CST1510 coursework.
**Data:** the country list from the the open [disease.sh API](https://disease.sh/v3/covid-19/countries), saved as `DATA/raw.csv`.


## Features

- **Register and log in** – (password hased with bcrypt)
- **SQLite database** – full CRUD using parameterised queries
- **Data page** page: – view, search sort
- **Dashboard** page: - metrics and charts
_ **Manage** page: add, edit and delete rows
- **AI chat page** – ask questions about the data using *(Groq AI service)*


## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt, Streamlit secrets |
| Data | pandas, requests |
| AI | Groq *(OpenAI library )* |

## Getting Started

**Prerequisites:** Python 3.11+ and Git.

```bash
git clone https://github.com/MarzogNahfawi/CST1510_CW2
cd CST1510_CW2
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python fetch_data.py               # download the data
python load_data.py                # load it into the database
streamlit run main.py
```

### Configuration

API keys are stored in `.streamlit/secrets.toml`. **Never commit this file.**

GET a free key at [console.groq.com](https://console.groq.com) Create `.streamlit/secrers,toml` and add:
```toml
API_KEY = "your-key-here"
```
Never commit this file

## Run the tests
```bash
python -m pystest
```

## Usage

1. **Register** a new account and **log in**.
2. Open the **Data** page to explore, filter and chart the data.
3. Add, edit or delete records.
4. Open the **Chat AI** page to ask questions about the data.

<img src="docs/screenshot-login.png" alt="Login page" width="400"> <img src="docs/screenshot-chat.png" alt="Chat AI page" width="400">

## Project Structure

| Path | Job |
|---|---|
|`main.py`| Register, log in , log out|
|`pages/`| 1_Data, 2_Dashboard, 3_Manage, 4_Ask_AI|
|`app_model`|ai, db, records, schema, session, users|
|`fetch_data.py`|Downloads and clean the data|
|`tests/`|test_project|


## Security

- Passwords **bcrypt** hash with a salt; plain-text passwords are never stored.
- All SQL uses **parameterised queries** to prevent SQL injection.
- API keys are kept in `.streamlit/secrets.toml`, which is listed in `.gitignore`.


## Author

**Marzoug Salim** · M01090910 · [GitHub](https://github.com/MarzogNahfawi/CST1510_CW2)
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** *disease.sh*
- **Libraries:** Streamlit, pandas, requests,bcrypt
- **Generative AI:** *Cluade was used for debugging Missing table on a fresh install. I typed the code and tested everything myself and i can explain it *

