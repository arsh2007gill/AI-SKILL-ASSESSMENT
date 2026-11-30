# AI Skill Assessment

An AI-powered interview preparation app built with Python and Streamlit. Pick a domain, answer interview-style questions, and get instant AI feedback on each answer, including what you did well and which points you missed.

## Features

- **Google sign-in:** log in securely with your Google account
- **Multiple domains:** practise questions across different skill areas
- **AI-generated questions and feedback:** each answer is evaluated by an LLM, with suggestions on missing points
- **Progress saved:** results are stored in a local SQLite database
- **Try another domain:** reset and start a new quiz in one click

## Tech Stack

| Part | Technology |
|------|-----------|
| Frontend / UI | Streamlit |
| Backend | Python |
| AI | LLM API (via `llm_service.py`) |
| Auth | Google OAuth 2.0 |
| Database | SQLite |

## Project Structure

```
├── app.py              # Main Streamlit app (UI and quiz flow)
├── auth.py             # Google OAuth login
├── config.py           # Loads settings and environment variables
├── db.py               # SQLite database functions
├── llm_service.py      # Calls the LLM to generate questions and feedback
├── requirements.txt    # Python dependencies
└── .env.example        # Template for environment variables
```

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/arsh2007gill/AI-SKILL-ASSESSMENT.git
cd AI-SKILL-ASSESSMENT
```

### 2. Create a virtual environment and install dependencies
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Set up environment variables
Copy `.env.example` to `.env` and fill in your own keys:
```bash
cp .env.example .env
```

### 4. Set up Google OAuth
1. Go to [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials.
2. Create an **OAuth client ID** (Web application).
3. Add `http://localhost:8501` as an authorized redirect URI.
4. Download the JSON and save it as `google_client_secret.json` in the project folder. Do **not** commit this file.

### 5. Run the app
```bash
streamlit run app.py
```
Then open http://localhost:8501 in your browser.

## Screenshots

_Add screenshots of the app here._

## Author

**Arsh Gill**: [@arsh2007gill](https://github.com/arsh2007gill)
