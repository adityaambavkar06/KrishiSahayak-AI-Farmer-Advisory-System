# 🌾 KrishiSahayak – AI-Based Marathi Farmer Advisory System

**कृषिसहायक – महाराष्ट्रातील शेतकऱ्यांसाठी AI आधारित कृषी मार्गदर्शन प्रणाली**

KrishiSahayak is an AI-powered farmer advisory system designed to help farmers in Maharashtra access agricultural information, government schemes, subsidies, policies and crop-related guidance in Marathi.

The system uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from authentic Marathi government documents and generate simple, context-based answers using a locally running Large Language Model (LLM).

Its main objective is to make agricultural information easier to understand, accessible and verifiable for farmers.

---

## 📌 1. Project Overview

Farmers often face difficulties finding accurate information about government agricultural schemes, subsidy eligibility, crop advisories and government policies.

Important information is frequently available in lengthy government documents and Government Resolutions (GRs), making it difficult for farmers to locate relevant details.

KrishiSahayak addresses this problem through an AI-based Marathi advisory platform.

Farmers can ask questions in Marathi and receive answers based on the available government agricultural documents.

The system retrieves relevant document sections, generates a response using a locally running language model and displays references to the original PDF documents and page numbers.

### Main Goals

- Make agricultural information accessible in Marathi.
- Help farmers understand government schemes and subsidies.
- Provide document-based agricultural guidance.
- Retrieve information from Maharashtra government agricultural documents.
- Reduce unsupported or misleading AI-generated answers.
- Provide source references so farmers can verify information.

**Project Type:** Academic Capstone Project  
**Domain:** Artificial Intelligence, Agriculture and Natural Language Processing  
**Primary Language:** Marathi  
**Target Users:** Farmers in Maharashtra

---

## 🎯 2. Problem Statement

Farmers may struggle to access and understand agricultural information because:

- Government documents can be lengthy and difficult to navigate.
- Scheme eligibility conditions may be spread across multiple documents.
- Information may be available in formal government language.
- Finding specific subsidy amounts, deadlines and conditions can take time.
- General AI chatbots may generate information that is not supported by official documents.

KrishiSahayak provides a document-grounded question-answering system to help address these challenges.

---

## 💡 3. Proposed Solution

KrishiSahayak combines document processing, multilingual semantic search, vector databases and local AI-based answer generation.

The system follows these steps:

1. Loads Marathi government agricultural PDF documents.
2. Extracts and processes document text.
3. Splits documents into smaller text chunks.
4. Generates multilingual embeddings.
5. Stores embeddings in ChromaDB.
6. Accepts questions in Marathi.
7. Retrieves relevant document sections.
8. Uses Llama 3.1 8B through Ollama to generate an answer.
9. Displays the answer with original document references and page numbers.

The system also provides a web dashboard with additional features for crop advisory and preliminary scheme eligibility checking.

---

## ✨ 4. Key Features

### 4.1 Marathi AI Question Answering

- Ask agricultural questions in Marathi.
- Retrieve relevant information from government documents.
- Generate simple Marathi responses.
- Display references to original government PDFs.
- Show page numbers for verification.
- Provide an insufficient-evidence response when supporting information is unavailable.

### 4.2 Crop Advisory (पीक सल्ला)

Provides focused agricultural guidance based on:

- Crop selection.
- Crop growth stage.
- Farmer-reported crop problems.
- Relevant information available in the indexed documents.

The feature uses the same retrieval and answer-generation pipeline.

### 4.3 Government Scheme Eligibility Checker (योजना पात्रता तपासा)

Helps farmers perform a preliminary comparison of their details against information found in government scheme documents.

It considers information such as:

- Scheme name.
- State.
- District.
- Landholding.
- Farmer category.
- Additional details.

Results are organized into categories:

- Criteria that appear satisfied.
- Criteria that appear not satisfied.
- Criteria that cannot be verified.

**Note:** This is an informational preliminary assessment, not an official government eligibility determination or approval.

### 4.4 Government Document-Based Answers

- Uses Marathi government agricultural PDFs.
- Retrieves relevant document sections.
- Preserves source document names and page numbers.
- Avoids generating unsupported scheme conditions or financial figures.
- Provides transparent references for verification.

### 4.5 Marathi Farmer Dashboard

The frontend provides four main sections:

1. प्रश्न विचारा – Ask a Question
2. पीक सल्ला – Crop Advisory
3. योजना पात्रता तपासा – Scheme Eligibility Checker
4. प्रकल्पाबद्दल – About the Project

---

## 🛠️ 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11–3.13 | Main programming language |
| FastAPI | Backend API |
| Uvicorn | API server |
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | Frontend functionality |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| Multilingual MiniLM | Marathi semantic embeddings |
| ChromaDB | Vector database |
| Llama 3.1 8B | AI answer generation |
| Ollama | Local LLM execution |
| Requests | Communication with Ollama |
| Docker | Optional container deployment |
| Git and GitHub | Version control and project hosting |

### Embedding Model

`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`

This multilingual embedding model helps represent Marathi text in vector form for semantic retrieval.

### Language Model

`llama3.1:8b`

The model runs locally through Ollama and generates answers using the retrieved document context.

---

## 🏗️ 6. System Architecture

The system contains five main stages.

### Stage 1: Document Collection

Marathi government agricultural PDFs are stored in the `data/pdfs/` directory.

### Stage 2: Document Processing

The `ingest.py` module:

- Extracts text from PDF documents.
- Handles certain legacy Devanagari font extraction issues.
- Cleans extracted text.
- Splits text into overlapping chunks.
- Stores processed chunks and metadata.

### Stage 3: Embedding and Vector Storage

The `index_documents.py` module:

- Loads processed document chunks.
- Generates multilingual embeddings.
- Stores embeddings in ChromaDB.
- Enables semantic similarity search.

### Stage 4: Retrieval-Augmented Generation

The `rag.py` module:

- Converts the farmer's question into an embedding.
- Retrieves relevant document chunks.
- Sends the retrieved context to the local Llama model.
- Generates a Marathi response.
- Returns source references and page information.

### Stage 5: Frontend and Backend Integration

The FastAPI backend connects the farmer-facing dashboard with the Python processing pipeline.

The frontend sends requests to the API, receives the response and displays the answer and its references.

### Architecture Flow

```text
       Marathi Government PDFs
                  |
                  v
          PDF Text Extraction
                  |
                  v
          Text Cleaning and
          Document Chunking
                  |
                  v
       Multilingual Embeddings
                  |
                  v
              ChromaDB
                  |
                  |
       Farmer Asks Question
                  |
                  v
        Marathi Query Processing
                  |
                  v
        Semantic Information Search
                  |
                  v
        Relevant Document Chunks
                  |
                  v
          Llama 3.1 8B (Ollama)
                  |
                  v
          Marathi AI Response
                  |
                  v
       Source PDF and Page References
                  |
                  v
          FastAPI Backend
                  |
                  v
          Farmer Web Dashboard
```

---

## 📂 7. Project Folder Structure

```text
KrishiSahayak/
│
├── backend/
│   ├── __init__.py
│   └── api.py
│
├── krishisahayak_frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── README.md
│
├── data/
│   ├── pdfs/
│   ├── sample_docs/
│   └── processed/
│
├── chroma_db/
│
├── tests/
│
├── features.py
├── ingest.py
├── index_documents.py
├── rag.py
├── check_setup.py
├── requirements.txt
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── .env.example
│
├── evaluation_report.json
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `ingest.py` | Extracts, cleans and chunks PDF documents |
| `index_documents.py` | Creates embeddings and manages vector search |
| `rag.py` | Implements the RAG question-answering pipeline |
| `features.py` | Implements crop advisory and scheme eligibility logic |
| `backend/api.py` | FastAPI backend and frontend serving |
| `check_setup.py` | Checks environment configuration |
| `requirements.txt` | Python dependencies |
| `evaluation_report.json` | Retrieval evaluation results |

---

## 📚 8. Dataset and Government Documents

The system uses Marathi agricultural documents related to Maharashtra government schemes, policies and crop advisories.

### Current Document Collection

| Metric | Value |
|---|---:|
| Government PDF documents | 15 |
| Total document pages | 59 |
| Processed text chunks | 154 |
| Unsupported files skipped | 0 |
| Files with processing errors | 0 |
| Pages without usable text | 0 |

The processed chunks preserve:

- Original PDF filename.
- Page number.
- Chunk index.
- Extracted text.
- Character count.

### Main Agricultural Topics

The documents cover subjects including:

- Cotton (कापूस)
- Soybean (सोयाबीन)
- Sugarcane (ऊस)
- Onion (कांदा)
- Government agricultural schemes.
- Subsidies and financial assistance.
- Agricultural policies and procedures.
- Government Resolutions (शासन निर्णय).

**Dataset note:** The real government documents are maintained separately from fictional sample documents used during early testing.

---

## ⚙️ 9. Installation and Setup

### Prerequisites

Before running the project, install:

1. Python 3.11, 3.12 or 3.13 (Python 3.12 recommended).
2. pip.
3. Ollama.
4. Git.
5. Sufficient system resources to run the local language model.

### Step 1: Clone the Repository

```bash
git clone https://github.com/SamarthSatpute/KrishiSahayak.git
```

Navigate into the project:

```bash
cd KrishiSahayak
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

For Ubuntu or WSL:

```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

### Step 4: Verify Environment

Run:

```bash
python check_setup.py
```

This checks whether the required environment components are available.

---

## 📄 10. Document Ingestion

The document ingestion process extracts and prepares Marathi government PDF content for semantic search.

Run:

```bash
python ingest.py --input-dir data/pdfs --output-dir data/processed
```

The process performs:

1. PDF text extraction.
2. Devanagari text repair where supported.
3. Text cleaning.
4. Chunk generation.
5. Metadata preservation.
6. Processed file generation.

### Generated Files

```text
data/
└── processed/
    ├── chunks.jsonl
    └── ingest_summary.json
```

The default chunk size is 1000 characters with an overlap of 150 characters.

---

## 🧠 11. Embedding Generation and ChromaDB

After document ingestion, create the vector database.

Run:

```bash
python index_documents.py --reset
```

This process:

1. Loads processed text chunks.
2. Generates multilingual embeddings.
3. Creates or resets the ChromaDB collection.
4. Stores vectors and source metadata.
5. Prepares the collection for semantic retrieval.

### Search Example

```bash
python index_documents.py --search "ऊसाची एफ.आर.पी. किती आहे?" --top-k 5
```

The search process returns relevant document sections with their metadata and retrieval scores.

### Marathi Query Processing

The system also supports:

- Marathi digit normalization.
- Dotted Marathi abbreviation normalization.
- Lexical overlap scoring.
- Transparent retrieval re-ranking.

The retrieval ranking uses:

`Rerank Score = Similarity + 0.3 × Lexical Score`

This helps improve retrieval for distinctive agricultural terms and numerical references.

---

## 🤖 12. Retrieval-Augmented Generation (RAG)

The RAG pipeline is implemented in `rag.py`.

### How RAG Works

1. The farmer submits a question in Marathi.
2. The question is converted into an embedding.
3. ChromaDB searches for relevant document chunks.
4. The retrieved context is passed to Llama 3.1 8B.
5. The model generates a response in simple Marathi.
6. The response is returned with source references.

### Start Ollama

Start the Ollama service:

```bash
ollama serve
```

Download the required model:

```bash
ollama pull llama3.1:8b
```

### Ask a Question

```bash
python rag.py --question "ऊसाच्या एफ.आर.पी.बद्दल या शासन निर्णयात काय सांगितले आहे?" --top-k 3
```

### Grounded Answer Generation

The system is designed to:

- Answer using retrieved document context.
- Avoid inventing scheme names or eligibility rules.
- Avoid unsupported subsidy amounts and deadlines.
- Provide source references.
- State when the available documents do not contain enough information.
- Avoid presenting old government orders as necessarily current.
- Avoid making official eligibility or approval decisions.

Source references are obtained from retrieved document metadata rather than generated by the language model.

---

## 🌐 13. Web Application and FastAPI Backend

The project includes a standalone frontend built with HTML, CSS and JavaScript.

FastAPI serves the frontend and exposes API endpoints.

### Start the Application

From the project root, run:

```bash
python -m uvicorn backend.api:app --host 127.0.0.1 --port 8000
```

Open the application:

```text
http://127.0.0.1:8000/
```

API documentation:

```text
http://127.0.0.1:8000/api/docs
```

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Checks API, Ollama and document library status |
| GET | `/api/options` | Returns crop, stage, scheme and category options |
| POST | `/api/ask` | Answers general agricultural questions |
| POST | `/api/crop-advisory` | Generates crop-focused advisory |
| POST | `/api/eligibility` | Performs preliminary scheme eligibility assessment |

### API Architecture

The frontend communicates with the FastAPI backend using HTTP requests.

The backend calls the existing RAG and feature functions rather than duplicating the processing logic.

This keeps the system modular and easier to maintain.

---

## 🧪 14. Testing and Evaluation

The project includes automated tests to verify the document processing, retrieval pipeline, feature logic and API behaviour.

### Run Automated Tests

```bash
python -m unittest discover tests
```

### Test Coverage

The test suite covers:

- PDF ingestion.
- Devanagari text repair.
- Empty-page detection.
- Embedding and indexing helpers.
- Model consistency checks.
- RAG pipeline behaviour.
- Marathi prompts.
- Crop advisory.
- Scheme eligibility.
- Query normalization.
- Retrieval re-ranking.
- FastAPI request validation.
- API error handling.
- Source citation mapping.
- Frontend static asset serving.

Most tests mock the Ollama calls, so the complete automated suite does not require loading the language model.

### Retrieval Evaluation

Run:

```bash
python tests/evaluate_retrieval.py
```

This evaluates retrieval against a labelled set of Marathi agricultural questions.

The evaluation report includes:

- Retrieved source documents.
- Expected source retrieval.
- Page-level matching.
- Cases requiring manual review.

The generated report is saved as:

`evaluation_report.json`

---

## 🐳 15. Docker Deployment

The application also supports optional Docker-based deployment.

### Start with Docker Compose

```bash
docker compose up -d --build
```

Access the application:

```text
http://localhost:8000/
```

Access API documentation:

```text
http://localhost:8000/api/docs
```

### Check Container Status

```bash
docker compose ps
```

### Stop the Application

```bash
docker compose down
```

### Run Ollama in Docker (Optional)

```bash
docker compose --profile ollama up -d --build
```

Download the model inside the Ollama container:

```bash
docker compose --profile ollama exec ollama ollama pull llama3.1:8b
```

Docker is optional; the project can also be run directly using Python and Ollama.

---

## 🔒 16. Reliability and Limitations

KrishiSahayak is designed to provide document-grounded information, but it has limitations.

### Reliability Measures

- Answers are based on retrieved document context.
- Source metadata is preserved independently of generated answers.
- Insufficient evidence is handled explicitly.
- Unsupported claims are discouraged by the system prompt.
- Scheme eligibility is presented as preliminary.
- Older government orders are not automatically treated as current.

### Known Limitations

1. **Legacy Marathi Fonts:** Some government PDFs use legacy Devanagari fonts that can produce extraction errors. The system attempts to repair these issues.

2. **Manual Review:** Some pages in `6.pdf` and `13.pdf` are flagged for manual review because of remaining font-related extraction artefacts.

3. **No OCR:** The current document collection has usable text layers. OCR is not included for scanned image-only PDFs.

4. **Limited Document Collection:** Answers are restricted to information available in the indexed documents.

5. **Retrieval Limitations:** Some date formats and exact numerical queries may not retrieve the expected document.

6. **Preliminary Eligibility:** The eligibility checker is an informational aid and cannot replace official government verification.

7. **Local Model Requirements:** Running Llama 3.1 8B requires sufficient hardware resources.

8. **Current Scheme Status:** Government scheme conditions can change. Farmers should verify current details with the relevant official government department.

---

## 🚀 17. Future Enhancements

Potential future improvements include:

- Multi-turn conversational question answering.
- Marathi OCR support for scanned documents.
- Support for additional Indian languages.
- Expanded agricultural document collections.
- Improved retrieval for dates and numerical queries.
- Additional crop advisory categories.
- Improved farmer accessibility.
- Mobile-friendly interface enhancements.
- More extensive retrieval evaluation.

---

## 📖 18. Learning Outcomes

This project provides practical experience in:

- Artificial Intelligence and Natural Language Processing.
- Retrieval-Augmented Generation.
- Multilingual semantic search.
- Sentence Transformers and embeddings.
- Vector database management.
- PDF text extraction and preprocessing.
- Marathi language processing.
- Local Large Language Model integration.
- FastAPI backend development.
- Frontend and backend integration.
- API development and testing.
- Docker-based application deployment.
- Source-grounded AI response generation.

---

## ⚠️ 19. Disclaimer

KrishiSahayak is an academic project developed for educational and informational purposes.

The information provided by the application is based on the government documents available in its document collection.

The application does not represent an official government service and does not guarantee the accuracy or current validity of every scheme, policy or advisory.

Farmers should verify important agricultural decisions, financial information and scheme eligibility with the relevant government department or authorized agricultural officer.

The eligibility checker provides preliminary information only and does not constitute official approval.

---

## 👨‍💻 20. Project Contributors

**Project:** KrishiSahayak – AI-Based Farmer Advisory System

**Domain:** Artificial Intelligence and Agriculture

**Repository:** https://github.com/SamarthSatpute/KrishiSahayak

Add the actual project team members and their contributions here.

---

## 📜 21. License

No license is currently specified in this repository. Please check the permissions and ownership of the source code and government documents before reusing or distributing project materials.

---

**KrishiSahayak – Making Agricultural Knowledge More Accessible to Farmers Through AI.**

**कृषी माहिती, आता सोप्या मराठीत! 🌱**
