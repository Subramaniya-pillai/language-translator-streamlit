# Language Translator Streamlit App

Interactive Streamlit app that translates text using Google's Gemini API via LangChain.

## Local Setup

1. Create and activate a Python 3.13+ environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the app:
   ```bash
   streamlit run app.py
   ```
4. When the app opens, paste your Google API key in the sidebar and enter the text to translate.

## Deployment (Streamlit Community Cloud)

1. Push this project to a GitHub repository.
2. On https://share.streamlit.io, create a new deployment pointing to `app.py`.
3. Add `GOOGLE_API_KEY` under the app's **Secrets** settings.

## Notes

- Keep your API keys private; do not store them directly in version control.
- `.env` is ignored by git so you can keep local secrets if needed.

