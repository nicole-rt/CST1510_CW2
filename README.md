# CST1510_CW2
# CST1510_CW2 – Earthquake Data Application

## Project Overview

This project is a Python-based earthquake data application developed as part of the CST1510 module at Middlesex University.

The application allows users to register, log in, explore earthquake records, search and manage data, view charts and dashboards, and ask an AI assistant questions about the dataset.

## Dataset

The application uses earthquake data containing 500 records.

The dataset includes:
- Earthquake time
- Location
- Magnitude
- Magnitude type
- Depth in kilometres
- Significance
- Tsunami indicator

The data is stored locally in an SQLite database.

**Data source:** USGS Earthquake API – https://earthquake.usgs.gov/fdsnws/event/1/

## Features

### 1. User Login and Registration
- Register a new account.
- Log in using a username and password.
- Passwords are securely hashed using bcrypt.
- User sessions are managed using Streamlit.

### 2. Data Page
- View earthquake records.
- Search records by column and text.
- Sort and filter the data.

### 3. Dashboard
- View summary statistics.
- Filter earthquake records.
- Display charts and visualisations.

### 4. Manage Data
- Add new records.
- Edit existing records.
- Delete records.

### 5. Ask AI
- Ask questions about the earthquake dataset.
- Receive AI-generated answers using the Groq API.
- Maintain conversation history.
- Clear the chat when needed.

## Technologies Used

- Python
- Pandas
- SQLite
- Streamlit
- Matplotlib / Plotnine
- Groq API
- OpenAI Python library
- Bcrypt
- Pytest

## Project Structure

| File or Folder | Purpose |
|---|---|
| `app_model/` | Database, users, records, sessions and AI functions |
| `pages/` | Streamlit application pages |
| `DATA/` | Local database and data files |
| `tests/` | Automated project tests |
| `.streamlit/` | Private API key settings |
| `main.py` | Main Streamlit application |
| `fetch_data.py` | Retrieves earthquake data |
| `load_data.py` | Loads data into SQLite |
| `requirements.txt` | Required Python libraries |
| `README.md` | Project documentation |

## Installation

Clone the repository and open the project folder.

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

Load the earthquake data into the database:

```bash
python load_data.py
```

Start the application:

```bash
streamlit run main.py
```

## AI API Key Setup

The Ask AI page requires an API key.

1. Create a free Groq account at https://console.groq.com/
2. Create an API key.
3. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`.
4. Add your API key to `secrets.toml`.

Example:

```toml
AI_API_KEY = "your-api-key-here"
```

**Important:** Never upload `secrets.toml` or your actual API key to GitHub.

## Running Tests

Run the automated tests using:

```bash
python -m pytest tests
```

The tests check user authentication, database operations, data summaries and AI functions without requiring a live AI connection.

## Security

- Passwords are stored as bcrypt hashes.
- API keys are kept in private configuration files.
- The SQLite database is stored locally.
- Automated tests use temporary databases.
