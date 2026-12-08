# Letters Left Unsent

A quiet corner of the internet for the words we never got to say. **Letters Left Unsent** lets people write and release anonymous letters—apologies, confessions, goodbyes, or unspoken thoughts—into a shared public wall, giving closure to feelings meant for someone else without ever needing to hit send.

Built with FastAPI and deployed on Vercel, it uses Neon Postgres for persistence, Brevo for email verification, and ONNX models for automated content moderation.

---

## Tech Stack

* **Backend:** FastAPI (Python)
* **Frontend:** Static HTML/CSS/JS (served via Vercel CDN)
* **Database:** PostgreSQL (Neon)
* **Email:** Brevo API
* **ML Filtering:** ONNX Runtime (Zero-shot classification)

---

## Project Structure

```text
├── public/            # Frontend assets served by Vercel's CDN
├── main.py            # FastAPI entry point (auto-detected by Vercel)
├── database.py        # Database connection and queries
├── auth.py            # User authentication and verification
├── ratelimit.py       # Request rate limiting
├── mailer.py          # Brevo email integration
├── ml_filter.py       # ONNX content moderation logic
├── build.py           # Downloads ONNX models at deploy time (configured in pyproject.toml)
├── check_setup.py     # Pre-deployment environment verification script
└── test_filter.py     # CLI utility to test the ML filter on sample text
```

---

## Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Configure environment settings:**
   ```bash
   cp .env.example .env
   ```
   Fill in your credentials inside `.env`.

3. **Create and activate a virtual environment:**
   * **Windows (Command Prompt):**
     ```cmd
     python -m venv .venv
     .venv\Scripts\activate
     ```
   * **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

4. **Install dependencies:**
   ```bash
   python -m pip install -r requirements-dev.txt
   ```

5. **Verify configuration:**
   ```bash
   python check_setup.py
   ```

6. **Start the development server:**
   ```bash
   python -m uvicorn main:app --reload
   ```
   The app will be available at `http://127.0.0.1:8000`.