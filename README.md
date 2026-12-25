# AI Video and Meeting Assistant

An AI-powered application that processes YouTube videos and local audio/video files to generate meeting summaries, extract actionable insights, and answer questions about the transcript using Retrieval-Augmented Generation (RAG).

## Features

- **YouTube and Local File Support:** Process YouTube videos and locally stored audio/video files.
- **Speech-to-Text:** Transcribe audio using OpenAI Whisper, with optional Sarvam AI transcription support.
- **AI Summarization:** Generate concise summaries of long transcripts using Groq.
- **Information Extraction:** Extract action items, key decisions, and important questions.
- **RAG-based Question Answering:** Ask questions about the transcript and retrieve relevant information.
- **Vector Storage:** Store transcript chunks using ChromaDB and Hugging Face embeddings.
- **Streamlit Interface:** Interact with the application through a web-based interface.

## Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Frontend | Streamlit |
| LLM | Groq |
| LLM Framework | LangChain |
| Speech Recognition | OpenAI Whisper, Sarvam AI |
| Embeddings | Hugging Face |
| Vector Database | ChromaDB |
| Audio Processing | FFmpeg, Pydub |
| Video Downloading | yt-dlp |

## Project Structure

```text
AI-Video-Assistant/
│
├── app.py
├── main.py
├── test.py
├── Requirements.txt
├── .gitignore
│
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
│
└── utils/
    └── audio_processor.py
```

## Prerequisites

- Python 3.12
- FFmpeg and FFprobe
- Deno (for yt-dlp JavaScript challenge support)
- Groq API key
- Sarvam API key (optional, for Sarvam transcription)

## Installation

1. Clone the repository:

```bash
git clone https://github.com/ArnavSingh2305/AI-Video-Assistant.git
cd AI-Video-Assistant
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```bash
pip install -r Requirements.txt
```

4. Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b

WHISPER_MODEL=small

SARVAM_API_KEY=your_sarvam_api_key
SARVAM_STT_MODEL=saaras:v2.5
```

The Sarvam API key is optional when using local Whisper transcription.

## Running the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal.

## How It Works

1. The application accepts a YouTube URL or local audio/video file.
2. Audio is downloaded or extracted and converted into WAV format.
3. Whisper or Sarvam AI generates the transcript.
4. The transcript is processed by the LLM to generate a title and summary.
5. Additional LLM chains extract action items, decisions, and questions.
6. The transcript is split into chunks, embedded, and stored in ChromaDB.
7. A RAG pipeline retrieves relevant transcript information to answer user questions.

## Acknowledgements

This project is based on the tutorial and original implementation by [Akarsh Vyas](https://github.com/AkarshVyas/AI-Video-Assistant-).

The project has been adapted for my own development environment, including the Groq LLM integration and related dependency and audio-processing updates.

## Author

**Arnav Singh**

- GitHub: [ArnavSingh2305](https://github.com/ArnavSingh2305)
