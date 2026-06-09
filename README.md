# AI Resume Screener

A Streamlit dashboard that uses GPT-4o mini to parse resumes and score candidates against configurable job requirements.

## Project structure

```
resume_screener/
├── app.py              # Streamlit UI
├── core.py             # Parsing logic, scoring engine, helper utilities
├── requirements.txt
├── .env.example        # Copy to .env and add your key
└── .gitignore
```

## Local setup

```bash
# 1. Clone / download the project
cd resume_screener

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add your OpenAI API key
cp .env.example .env
# Edit .env and replace sk-your-key-here with your real key

# 5. Run the app
streamlit run app.py
```

The app opens at http://localhost:8501

## Deploy to Streamlit Cloud (free)

1. Push the project to a **public or private GitHub repo**
2. Go to https://share.streamlit.io → "New app"
3. Select your repo and set `app.py` as the main file
4. Under **Secrets**, add:
   ```
   OPENAI_API_KEY = "sk-your-key-here"
   ```
   (Streamlit Cloud reads `st.secrets["OPENAI_API_KEY"]` — the `openai` library also checks `OPENAI_API_KEY` in the environment, so this works automatically)
5. Click **Deploy** — done!

## How scoring works

| Component | Max pts | Logic |
|---|---|---|
| Experience | 30 | Proportional to min requirement, capped at 30 |
| Required skills | 40 | % of required skills matched × 40 |
| Preferred skills | 20 | % of preferred skills matched × 20 |
| Education | 10 | Meets minimum level → 10, else 0 |

| Total | Decision |
|---|---|
| ≥ 80 | 🟢 STRONG HIRE |
| ≥ 60 | 🔵 PROCEED TO INTERVIEW |
| ≥ 40 | 🟡 MAYBE — NEEDS REVIEW |
| < 40 | 🔴 NOT SUITABLE |

## Customising the job requirements

All job config lives in the **sidebar** — no code changes needed.
To screen for a different role, just update the sidebar fields and re-run.
