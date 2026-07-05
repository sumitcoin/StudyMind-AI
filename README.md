# 📚 StudyMind AI

> **Your Personal AI Study Assistant Powered by Retrieval-Augmented Generation (RAG)**

StudyMind AI is an AI-powered application that enables students to transform their study materials into an intelligent, searchable knowledge base. Instead of manually searching through hundreds of pages of notes, books, PDFs, and presentations, students can simply ask questions in natural language and receive accurate answers along with the exact source file and page number.

This project demonstrates practical implementation of **Retrieval-Augmented Generation (RAG)**, **Vector Databases**, **LLMs**, and **Semantic Search**, making it an excellent portfolio project for AI and software engineering.

---

# 🚀 Features

* 📂 Select a folder containing study materials
* 📄 Supports multiple document formats

  * PDF
  * DOCX
  * PPTX
  * TXT
  * Markdown
* 📑 Automatic document parsing and text extraction
* ✂️ Intelligent document chunking
* 🧠 Embedding generation
* 🗂️ Vector Database storage
* 🔍 Semantic similarity search
* 💬 AI-powered chatbot interface
* 📖 Displays:

  * Answer
  * Source file
  * Page number
  * Relevant content snippet
* ⚡ Fast contextual retrieval
* 🔄 Incremental indexing for newly added documents
* 📊 Dashboard with indexing statistics

---

# 🏗️ Architecture

```text
                 Student
                    │
                    ▼
          Select Study Folder
                    │
                    ▼
        Document Parser (PDF/DOCX/PPT)
                    │
                    ▼
          Intelligent Text Chunking
                    │
                    ▼
          Embedding Generation
                    │
                    ▼
             Vector Database
                    │
                    ▼
        Semantic Similarity Search
                    │
                    ▼
              Large Language Model
                    │
                    ▼
     Answer + File Name + Page Number
```

---

# 🛠️ Technology Stack

## Backend

* Java 21
* Spring Boot
* Spring AI / LangChain4j
* Spring Security
* Maven

## Frontend

* Angular
* Bootstrap
* TypeScript

## AI

* OpenAI GPT
* Ollama (Local LLM Support)
* Hugging Face Embeddings

## Vector Database

* Qdrant
* ChromaDB
* Milvus

## Document Processing

* Apache PDFBox
* Apache Tika
* Apache POI

## Database

* PostgreSQL

## DevOps

* Docker
* Docker Compose

---

# 📂 Project Workflow

### Step 1

Select the folder containing study materials.

↓

### Step 2

StudyMind AI scans all supported documents.

↓

### Step 3

Text is extracted and divided into meaningful chunks.

↓

### Step 4

Embeddings are generated for each chunk.

↓

### Step 5

Embeddings are stored in the Vector Database.

↓

### Step 6

The student asks a question.

↓

### Step 7

Semantic Search retrieves the most relevant chunks.

↓

### Step 8

The LLM generates an answer using only the retrieved context.

↓

### Step 9

StudyMind AI displays:

* ✅ Answer
* 📄 Source File
* 📑 Page Number
* 📌 Matching Content

---

# 💬 Example

### Question

```
Explain the Producer Consumer problem.
```

### Response

```
Producer-Consumer is a classic synchronization problem...

Source:
Operating_System_Notes.pdf

Page:
42

Matching Content:
"The Producer Consumer problem illustrates..."
```

---

# 📁 Supported File Types

| Format | Supported |
| ------ | --------- |
| PDF    | ✅         |
| DOCX   | ✅         |
| PPTX   | ✅         |
| TXT    | ✅         |
| MD     | ✅         |

---

# ⭐ Future Enhancements

* OCR support for scanned PDFs
* Voice-based questioning
* Multi-language support
* Image understanding
* Mind map generation
* Quiz generation
* Flashcard generation
* Study progress analytics
* Mobile application
* Cloud synchronization

---

# 🎯 Learning Outcomes

This project demonstrates:

* Retrieval-Augmented Generation (RAG)
* Large Language Model integration
* Semantic Search
* Vector Embeddings
* Vector Databases
* Spring Boot development
* Angular application development
* Document Processing
* AI Chatbot implementation
* REST APIs
* Docker deployment

---

# 🤝 Contributing

Contributions, feature requests, and suggestions are welcome. Feel free to fork the repository, open issues, and submit pull requests.

---

# 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Sumit Singh**

If you found this project helpful, don't forget to ⭐ the repository.
