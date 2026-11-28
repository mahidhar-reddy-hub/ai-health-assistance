# AI Health Assistant

A full-stack health assistant with a React web interface and a FastAPI backend. It supports text chat, voice transcription, appointment management, and medical-image analysis.

## Features

- Chat with an AI assistant about health questions
- Convert uploaded audio to text and send it to the assistant
- Create, list, update, and cancel appointments
- Send appointment notifications through SMTP email
- Analyze uploaded images with OpenAI vision

## Project layout

```
.
├── agent-backend/       # FastAPI API and assistant logic
└── Interface/           # React + TypeScript frontend (Vite)
    ├── src/
    └── dist/             # Built frontend assets
```

## Requirements

- Python 3.8 or newer
- Node.js and npm
- FFmpeg (for voice transcription)
- An OpenAI API key
- SMTP credentials if appointment email notifications are needed

## Backend setup

From the repository root, create and activate a virtual environment, then install the backend packages:

```bash
cd agent-backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install fastapi uvicorn pydantic langchain langchain-openai openai python-dotenv python-multipart pydub python-dateutil
```

Create `agent-backend/.env` and configure the services you use:

```env
OPENAI_API_KEY=your_openai_api_key
EMAIL_SENDER=your_email@example.com
SMTP_PASSWORD=your_email_app_password
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
```

Install FFmpeg and make sure the `ffmpeg` executable is on your PATH. Start the API from `agent-backend/`:

```bash
python app.py
```

The API listens on http://localhost:8000. Interactive documentation is at http://localhost:8000/docs (ReDoc: http://localhost:8000/redoc).

## Frontend setup

In another terminal, from the repository root:

```bash
cd Interface
npm install
npm run dev
```

Vite prints the local frontend URL when the development server starts. To build the static frontend, run `npm run build` from `Interface/`.

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/chat` | Send a text message to the assistant |
| POST | `/voice-to-text` | Transcribe uploaded audio and process it |
| POST | `/analyze-image` | Analyze an uploaded image |
| POST | `/appointments` | Create an appointment |
| GET | `/appointments/{user_id}` | List a user's appointments |
| PUT | `/appointments/{appointment_id}` | Update an appointment |
| DELETE | `/appointments/{appointment_id}` | Cancel an appointment |

## Configuration and safety

Keep API keys and SMTP passwords in your local environment file; do not commit secrets. The sample configuration above is for local development. This project handles sensitive health-related information and is not, by itself, a production-ready or compliant medical service. Add appropriate authentication, authorization, privacy, and security controls before deployment. AI output is informational and is not a substitute for professional medical care.
