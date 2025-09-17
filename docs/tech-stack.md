# Tech Stack

This project combines a **core local-first architecture** with modern backend/frontend services (Clerk, Convex) and advanced multimodal + empathy features.

---

## Core Backend
- **FastAPI (Python)** → API & WebSocket server
- **Ollama (Llama 3.1)** → Local private LLM
- **Google Gemini API** → Cloud fallback LLM
- **LangChain** → Prompt/chain orchestration
- **Whisper (local)** → Speech-to-Text (STT)
- **HuggingFace Transformers**
  - BART → Summarization
  - RoBERTa → Text sentiment
  - Wav2Vec2 / SpeechBrain → Audio emotion
  - FER / DeepFace → Facial emotion recognition
- **SQLite + SQLAlchemy** → Local user/session DB
- **ChromaDB** → Long-term semantic memory
- **ffmpeg** → File preprocessing

---

## Modern Backend Additions
- **Convex** → Realtime database + reactive state sync for sessions and personalization
- **Redis** → Cache for emotion states / conversation context
- **Docker** → Containerized backend & frontend
- **Prometheus + Grafana** → Monitoring

---

## Frontend
- **React.js** → Web app
- **Clerk** → Authentication & user management
- **Convex Client** → Live state sync between frontend and backend
- **Web Speech API, react-webcam, MediaRecorder** → Capture mic + camera
- **React Three Fiber / ReadyPlayerMe** → 3D avatar integration (future)
- **Multilingual UI** → Dynamic translation and localization

---

## DevOps
- **GitHub Actions** → CI/CD (tests, lint, deploy)
- **Terraform / Docker Compose** → Infra-as-code + orchestration
- **Monitoring** → Logs + metrics dashboards
