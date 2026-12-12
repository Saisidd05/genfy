# Nexa AI

Nexa AI is a real-time AI chat assistant powered by the Google Gemini API. It keeps `GEMINI_API_KEY` safely on the server while providing both a responsive **FastAPI + SSE web interface** (ready for live Render deployment) and a **Streamlit interface**.

> **Vercel deployment:** Vercel Functions have a read-only project filesystem. Nexa AI automatically uses `/tmp/nexa_users.db` there so chat and sign-up requests work. `/tmp` is temporary, so configure a managed Postgres database before relying on user accounts in production.

## Features

- **Real-time streaming responses** via Server-Sent Events (`POST /api/chat/stream`) and `st.write_stream`, with mid-stream stop support
- **Structured JSON responses** powered by Gemini schema-enforced outputs (`summary`, `key_points`, `action_items`, `follow_ups`, `confidence`)
- **Multi-turn conversation management** with saved chat sessions, context-window trimming, and custom system instructions
- **Parameter & token optimization** (`model`, `temperature`, `top_p`, `max_tokens`, and `history_window`)
- **Robust error handling** with error classification (`auth_error`, `rate_limited`, `safety_blocked`, `budget_exceeded`, `network_error`) and automatic exponential-backoff retries on transient errors
- **API cost management** with per-message and session token counters, estimated USD cost tracking, and configurable session budget caps

## Tech stack

- **Core LLM Layer**: Python, Google GenAI SDK (`google-genai`), Pydantic, `python-dotenv`
- **Web App**: FastAPI, Uvicorn, HTML, CSS, JavaScript (SSE streaming)
- **Interactive Prototype**: Streamlit (`app.py`)

## Run locally

1. Activate the virtual environment and install dependencies:

   ```powershell
   cd Nexa-AI
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and add your Gemini API key:

   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=gemini-3.5-flash-lite
   SESSION_BUDGET_USD=0.50
   ```

3. Start the real-time FastAPI web app:

   ```powershell
   uvicorn main:app --reload
   ```

   Open `http://127.0.0.1:8000` in your browser.

   Or run the Streamlit UI:

   ```powershell
   streamlit run app.py
   ```

## Deploy on Render (Live Website)

1. Push `Nexa-AI` to a GitHub repository.
2. In Render, select **New +** -> **Blueprint** and connect the repository (or configure `render.yaml`).
3. Set `GEMINI_API_KEY` as a secret environment variable.
4. Render builds with `pip install -r requirements.txt` and starts:

   ```text
   uvicorn main:app --host 0.0.0.0 --port $PORT
   ```

## Project structure

```text
Nexa-AI/
├── llm_service.py      # Shared Gemini client, streaming, structured JSON, cost & error handling
├── main.py             # FastAPI backend with SSE streaming (/api/chat/stream) & REST endpoints
├── app.py              # Streamlit real-time chat interface
├── static/
│   ├── index.html      # Web chat UI
│   ├── styles.css      # Responsive styling
│   └── app.js          # Real-time SSE client, Markdown/structured cards, history & budget UI
├── requirements.txt
├── render.yaml
├── .env.example
└── .gitignore
```
