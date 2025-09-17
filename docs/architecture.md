# Technical Architecture & Data Flow

## Flow
1. User sends text/audio/video → Backend
2. FastAPI receives request
3. Background tasks handle slow analysis (sentiment, audio, video)
4. Router detects intent
5. Specialist agent generates empathetic response
6. Memories retrieved from ChromaDB
7. Response returned to frontend
8. Background analysis pushes updates via WebSocket

## Diagram
```mermaid
flowchart LR
  User --> Frontend
  Frontend --> FastAPI
  FastAPI --> Router
  Router --> Agents
  Agents --> Memory[(ChromaDB)]
  Agents --> SQLite[(SQLite)]
  Agents --> Ollama
  Router --> Whisper
  Router --> FER
  Router --> HuggingFace
