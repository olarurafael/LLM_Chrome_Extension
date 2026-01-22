## Secure Multi-User Chrome Extension with Local LLM Integration

**Final Thesis Project – Computer Engineering (2024)**  
**Author:** Rafael Dorinel Olaru

---

## Overview

This project is a Chrome extension developed as my final-year thesis.  
Its purpose is to help users quickly understand online articles by allowing them to ask questions or request summaries directly from the page they are viewing.

Unlike most similar extensions, this project does **not rely on external AI APIs**.  
All text processing is done using a **locally hosted language model**, with a custom backend that supports multiple users securely.

---

## Motivation

Reading online content often involves going through a large amount of unnecessary or repetitive information.  
I wanted to explore whether modern NLP models could be integrated directly into the browser in a way that is:
- fast enough for everyday use
- privacy-friendly
- technically realistic to self-host

This project was also an opportunity to work end-to-end on a system involving:
- browser extension development
- backend APIs
- authentication
- databases
- and local LLM inference

---

## What the Extension Does

- Allows users to ask questions about the currently open webpage
- Generates concise summaries of articles
- Extracts relevant page content automatically
- Maintains per-user conversation history
- Runs entirely on a self-hosted backend

The extension UI is intentionally minimal and non-intrusive, similar to common chat-based tools.

---

## System Architecture

The application is split into two main parts:

### Frontend (Chrome Extension)

- Built using vanilla **JavaScript, HTML, and CSS**
- Uses **Chrome Manifest V3**
- Background scripts extract text content from `<article>` and `<main>` tags
- Messages are stored locally using Chrome storage
- Authentication tokens are securely stored and reused between sessions

### Backend

- Implemented using **FastAPI (Python)**
- Handles authentication, user management, and request processing
- Uses **Redis** for:
  - user data
  - conversation history
- Runs a **Mistral 7B** language model locally
- Served behind **nginx** with HTTPS enabled using **Certbot**

---

## Language Model Integration

The backend uses a locally hosted **Mistral 7B** model for text generation.

Key points:
- Quantized inference to reduce hardware requirements
- Simple retrieval-augmented logic:
  - page content is only included when relevant
- Conversation context is managed per user
- No third-party inference APIs are used

This setup allows the system to remain private while still providing useful results.

---

## Authentication and Security

- User accounts with registration and login
- Passwords hashed using **BCrypt**
- **JWT access tokens** for authenticated requests
- HTTPS enforced end-to-end
- Separate Redis databases for users and conversations

---

## Technologies Used

### Frontend
- JavaScript (Vanilla)
- HTML / CSS
- Chrome Extensions API (Manifest V3)

### Backend
- Python 3.10
- FastAPI
- Redis
- OAuth2 / JWT
- nginx
- Certbot

### NLP / AI
- Mistral 7B
- Hugging Face Transformers
- LangChain
- Quantized inference

---

## Results

The final system is stable and usable for everyday browsing:
- Response times are reasonable despite local inference
- Multiple users are supported simultaneously
- Conversation history is handled reliably
- The extension remains lightweight and non-intrusive

---

## Limitations and Future Work

- Improve retrieval logic using embeddings and a vector database
- Add streaming responses from the model
- Better handling of complex or poorly structured webpages
- Support for additional browsers

---

## Academic Context

This project was developed as my **final bachelor thesis** in Computer Science (2024).  
It combines topics from:
- web development
- backend systems
- security
- and applied natural language processing

---

## Author

**Rafael Dorinel Olaru**  
Final-year Computer Science student  
Interested in backend development, systems, and applied AI
