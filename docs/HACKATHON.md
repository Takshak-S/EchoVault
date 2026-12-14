# EchoVault — High-Level Documentation

[Source repository](https://github.com/Takshak-S/EchoVault)

## 1. Overview

EchoVault is an offline, on-device multimodal semantic memory engine for Android. It indexes meaningful on-screen visual context and user-triggered voice notes locally on the smartphone, enabling natural-language search and recall without relying on cloud servers.

## 2. Problem Statement & Target Users

- **Target Users:** Students, developers, researchers, and working professionals who deal with fragmented information daily across messaging apps, PDFs, browsers, lectures, and quick verbal conversations.
- **The Problem:** Important details—such as an invoice amount in a chat, a specific clause in a PDF, a shared link, or a spoken reminder—get scattered across apps and forgotten. Standard keyword search fails when users only remember the context rather than the exact words, while cloud-based recall tools require an internet connection and send personal screen and voice data to external servers.

## 3. Core Features

- **Automated Screen Context Indexing:** Captures screen changes in the background and filters out static or duplicate screens so only meaningful updates are processed.
- **On-Demand Voice Note Indexing:** Transcribes voice notes locally when triggered by the user via an in-app button, floating shortcut, or Quick Settings tile.
- **Hybrid Search:** Combines semantic vector search with keyword matching so users can find both exact terms (like IDs or links) and broader contextual queries.
- **Local AI Answer Synthesis:** Uses an on-device language model to summarize top matching screen and voice snippets into a direct answer with timestamp references.
- **Visual Timeline:** Displays captured screen frames chronologically so users can browse past activity and copy text directly from saved screenshots.
- **Cross-Device Handoff (iQOO Office Kit):** Shares retrieved memory cards, extracted links, and screenshots from the phone to a paired laptop.
- **Privacy Controls:** Runs offline on the device and pauses screen capture on sensitive screens (such as banking or password windows) and user-selected excluded apps.

## 4. System Architecture

### 4.1 Presentation & Cross-Device Layer

- **Android App Interface:** Built with Kotlin and Jetpack Compose, providing the search bar, AI summary card, chronological visual timeline, and app exclusion settings.
- **Desktop Bridge:** Uses iQOO Office Kit to transfer selected screenshots, extracted text, and links between the phone and a paired PC.

### 4.2 Multimodal Capture Layer

- **Screen Capture Pipeline:** Uses Android MediaProjection to sample screen frames and applies perceptual hashing to skip unchanged frames before text extraction.
- **Audio Capture Pipeline:** Uses Android AudioRecord to capture microphone input when triggered by the user and passes the audio to the local transcription model.

### 4.3 On-Device AI Layer

- **Text Extraction (OCR):** Uses Google ML Kit Text Recognition locally to extract text from captured screen frames.
- **Speech-to-Text:** Uses a quantized local Whisper model (whisper-tiny) to transcribe voice notes into text.
- **Text Embeddings:** Uses a quantized all-MiniLM-L6-v2 model to convert extracted screen text and voice transcripts into vector embeddings.
- **Local LLM Synthesis:** Loads a quantized small language model (such as Gemma 3 1B or Qwen 2.5 1.5B) on demand at query time to generate answers grounded in the retrieved text snippets, unloading it when idle to save memory.

### 4.4 Local Storage Layer

- **Hybrid Database:** Stores extracted text, timestamps, source app identifiers, and vector embeddings locally in SQLite using full-text search alongside vector similarity indexing.
- **Media Storage:** Saves deduplicated screen captures as compressed WebP images in app-private storage with automatic cleanup for older unpinned entries.

## 5. End-to-End Workflows

### Indexing Workflow

1. The background capture service samples a screen frame and compares its perceptual hash against the previous frame.
2. Unchanged frames are discarded; changed frames are saved locally as compressed WebP images.
3. Local OCR extracts visible text from the frame (or Whisper transcribes a recorded voice note).
4. The extracted text is converted into a vector embedding and saved in the local SQLite index along with its timestamp and source app.

### Search & Recall Workflow

1. The user enters a query in EchoVault.
2. The query is converted into a vector embedding on-device and matched against stored records using both semantic similarity and keyword matching.
3. Matching screenshot and voice records are displayed in the UI.
4. The on-demand local LLM processes the top matching snippets and generates a concise answer citing the relevant timestamps.
