
# Phoenix AI – Requirements Document

## 1. Overview
Phoenix AI is an AI-powered virtual assistant designed to improve access to public services, government schemes, scholarships, education, and skill-training information.  
The platform focuses on **simplicity, accessibility, local language support, and low digital literacy users**, with both online and offline capabilities.

## 2. Problem Statement
Information about government schemes and public services is:
- Spread across multiple complex websites
- Difficult to understand for non-technical users
- Mostly available only in English
- Hard to access with low or unstable internet connectivity

## 3. Objectives
- Provide **clear, simplified explanations** instead of just links
- Enable **voice-first and local-language interactions**
- Work in **low-bandwidth or offline environments**
- Guide users step-by-step through eligibility and application processes
- Ensure **accuracy, fairness, and trust**

## 4. Target Users
- Rural and semi-urban communities
- Individuals with low digital literacy
- Students seeking scholarships or training
- Citizens accessing government schemes
- NGOs and support staff assisting communities

## 5. Functional Requirements

### 5.1 User Interaction
- Users can interact via:
  - Web / Kiosk interface
  - Mobile phone (voice or text)
  - WhatsApp chatbot
- Support login and basic user profiles
- Simple UI with large buttons and minimal text

### 5.2 Voice & Language Support
- Speech-to-text for voice queries
- Text-to-speech for responses
- Automatic language detection
- Support for regional and local Indian languages

### 5.3 AI Query Understanding
- Analyze user queries using an LLM + reasoning engine
- Understand intent and context
- Ask follow-up questions if required

### 5.4 Information Retrieval (RAG)
- Retrieve information only from verified sources
- Use government PDFs, policies, and official datasets
- Avoid hallucinations using Retrieval-Augmented Generation

### 5.5 Eligibility & Decision Logic
- Match user profile with scheme eligibility rules
- Clearly explain:
  - Eligible schemes
  - Required documents
  - Application steps

### 5.6 Offline & Low-Internet Mode
- Basic information access in offline mode
- Core data available via embedded/local storage
- Enhanced features available when online

### 5.7 Human-in-the-Loop
- Escalate complex cases to:
  - NGO workers
  - Government support staff
- Allow feedback and validation

### 5.8 Notifications
- SMS alerts for updates and reminders

### 5.9 Monitoring & Governance
- Audit logs for conversations
- Ensure data privacy and fairness
- Monitor system performance and accuracy

## 6. Non-Functional Requirements
- High usability and accessibility
- Fast response time
- Secure handling of user data
- Scalable backend architecture
- Easy deployment for hackathon demos

## 7. Technology Requirements

### Frontend
- HTML, CSS, JavaScript, React

### Backend
- FastAPI (Python)
- REST APIs

### AI & NLP
- LLM (OpenAI GPT / LLaMA)
- LangChain for orchestration
- Prompt engineering for civic use-cases

### Voice & Language
- Speech-to-Text: Whisper / Google Speech API
- Text-to-Speech: Google TTS / Amazon Polly
- Language Detection: fastText

### RAG & Data
- Vector DB: FAISS
- Embeddings: Sentence Transformers / OpenAI
- Data sources: Government documents

### Database
- PostgreSQL / SQLite
- Redis / in-memory cache

### Deployment
- Docker
- AWS EC2 / Render / Railway
- GitHub for version control
