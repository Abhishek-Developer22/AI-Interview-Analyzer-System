# Hire Sense AI — AI Interview Analyzer System

A real-time AI-powered mock interview and coaching platform built with **Django**, **Django Channels (Daphne/ASGI)**, **WebSockets**, **TensorFlow/Keras**, **OpenCV**, **Librosa**, **Groq Whisper**, and **OpenRouter LLMs**.

Candidates can log in, select an interview stream, answer dynamically generated interview questions on camera and microphone, receive live facial emotion, confidence, tone, and filler-word feedback, and get automated LLM grading on their spoken responses.

---

## Features

- **Real-Time Multimodal WebSocket Streaming**
  - **`ws/video/` (`VideoConsumer`)**: Processes live webcam JPEG frames asynchronously, runs face detection and emotion classification, and streams back annotated frames with 1–10 confidence scores.
  - **`ws/audio/` (`AudioConsumer`)**: Streams raw PCM microphone audio into a rolling Voice Activity Detection (VAD) buffer for real-time speech transcription, tone analysis, and filler-word tracking (`um`, `uh`, `ah`, `mm`).
- **Computer Vision Engine (`coach/vision_engine.py`)**
  - Detects faces using OpenCV's Haar Cascade (`haarcascade_frontalface_default.xml`).
  - Classifies 7 facial emotions (`Angry`, `Disgust`, `Fear`, `Happy`, `Sad`, `Surprise`, `Neutral`) using a TensorFlow/Keras CNN (`ml_models/emotion_model.h5`) and maps predictions to a 1–10 confidence score.
- **Audio & Speech Engine (`coach/audio_engine.py`)**
  - Uses VAD to segment speech phrases and **Librosa** for acoustic/tone analysis.
  - Uses the **Groq Whisper API** for low-latency transcription with overlap trimming and hallucination filtering.
- **LLM Question Generation & Answer Grading (`coach/views.py`)**
  - Integrates the **OpenRouter API** to generate stream-specific interview questions and grade candidate transcripts with structured feedback.
- **Candidate Portal & History**
  - User registration/login, candidate dashboard, live interview session view, real-time coach dashboard, and SQLite persistence for interview results.

---

## Tech Stack

- **Backend & Real-Time:** Python, Django 5, Django Channels, Daphne (ASGI), WebSockets, SQLite
- **Computer Vision:** TensorFlow / Keras, OpenCV, NumPy
- **Audio Processing:** Librosa, SoundFile, Groq API (Whisper)
- **LLM Integration:** OpenRouter API (`requests`)
- **Configuration:** `python-dotenv`

---

## Project Structure

```text
AI Interview Analyzer System/
├── coach/
│   ├── audio_engine.py      # VAD, Librosa tone analysis, Groq Whisper transcription
│   ├── vision_engine.py     # OpenCV face detection & TensorFlow emotion/confidence model
│   ├── consumers.py         # Async WebSocket consumers (VideoConsumer, AudioConsumer)
│   ├── routing.py           # WebSocket URL routes (ws/video/, ws/audio/)
│   ├── models.py            # TestStream & InterviewResult models
│   ├── views.py             # Auth, dashboards, OpenRouter question generation & grading
│   ├── urls.py              # HTTP routes
│   ├── templates/           # HTML templates
│   └── static/              # Frontend assets
├── hiresense/
│   ├── asgi.py              # ASGI entry point (HTTP + WebSocket routing)
│   ├── settings.py          # Django & API configuration
│   └── urls.py              # Root URL routing
├── ml_models/
│   └── emotion_model.h5     # Pre-trained Keras facial emotion model
├── manage.py
└── requirements.txt
```

---

## Setup & Installation

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd "AI Interview Analyzer System"
```

### 2. Create and activate a virtual environment
**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```
*(If using TensorFlow 2.21+, ensure `protobuf>=6.31.1` is installed.)*

### 4. Configure environment variables
Create a `.env` file in the project root:
```env
DJANGO_SECRET_KEY=your-django-secret-key
DEBUG=True
GROQ_API_KEY=your-groq-api-key
OPENROUTER_API_KEY=your-openrouter-api-key
```

### 5. Run database migrations
```bash
python manage.py migrate
```

### 6. Start the development server
```bash
python manage.py runserver
```
Daphne (ASGI) will start at `http://127.0.0.1:8000/`.

---

## Key Routes

| Route | Purpose |
| :--- | :--- |
| `/` | Redirects to the candidate dashboard |
| `/register/`, `/login/`, `/logout/` | Candidate authentication |
| `/candidate/` | Candidate dashboard |
| `/interview/<stream_id>/` | Live AI interview session |
| `/coach/` | Real-time Vision + Audio coach dashboard |
| `/generate-question/` | Generate an interview question via OpenRouter |
| `/grade/` | Grade candidate answer via OpenRouter |
| `/admin/` | Django admin panel |
| `ws/video/` | WebSocket endpoint for live video frames |
| `ws/audio/` | WebSocket endpoint for live PCM audio chunks |
