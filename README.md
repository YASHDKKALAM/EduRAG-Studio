# EduRAG-Studio 🎓🤖
### Local LLM + RAG Powered Educational Video Generation Platform

**Transforming School Textbooks into Intelligent Educational Videos**

EduRAG-Studio is an AI-powered educational content generation platform designed to transform textbooks, school documents, and learning resources into engaging educational videos for **Playgroup to Grade 10**.

The platform uses locally hosted Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), vector databases, and AI-powered video generation to create curriculum-oriented educational content.

Our primary objective is to build a textbook-grounded AI system that understands educational material, retrieves relevant information, generates structured explanations, and converts them into visual learning experiences.

---

# 🎯 Project Objectives

- Build a local LLM-based educational content generation system.
- Process textbooks and school documents into machine-readable knowledge.
- Implement an efficient RAG pipeline for accurate information retrieval.
- Experiment with Qwen models and other open-source LLMs.
- Implement embedding models for semantic search.
- Store and retrieve textbook knowledge using ChromaDB.
- Experiment with different chunking and retrieval strategies.
- Implement reranking to improve retrieval relevance.
- Generate grade-specific educational scripts.
- Convert generated scripts into educational videos.
- Develop a React-based interface for document and video management.
- Maintain privacy through local model deployment wherever possible.

---

# 🏗️ Proposed System Architecture

```mermaid
flowchart TD
    A[React Frontend] --> B[Document Upload]
    B --> C[PDF / DOCX / MD / Images]
    C --> D[Document Processing]
    D --> E[PDF to Markdown]
    E --> F[Text Cleaning and Extraction]
    F --> G[Chunking Strategies]
    G --> H[Embedding Generation]
    H --> I[ChromaDB]

    J[User Query / Video Request] --> K[Query Processing]
    K --> L[Embedding Generation]
    L --> I
    I --> M[Similarity Search]
    M --> N[Reranking]
    N --> O[Relevant Context]
    O --> P[Local LLM - Qwen]
    P --> Q[Educational Script Generation]
    Q --> R[Video Generation Pipeline]
    R --> S[Final Educational Video]
```

---

# 📚 Implementation Roadmap

## Phase 1: Textbook and Document Ingestion

**Objective:** Build a document ingestion pipeline that can understand our school textbooks and educational resources.

### Supported Input Formats

- PDF textbooks
- DOCX documents
- Markdown files
- TXT files
- PNG and JPG images
- Scanned textbook pages
- Educational reference materials
- Existing video references

### Implementation Tasks

- [ ] Create a document upload pipeline.
- [ ] Implement PDF text extraction.
- [ ] Convert PDF documents into Markdown.
- [ ] Implement OCR for scanned textbooks.
- [ ] Extract images, tables, headings and paragraphs.
- [ ] Clean and normalize extracted content.
- [ ] Preserve chapter and page-level metadata.
- [ ] Organize textbooks by grade, subject and chapter.
- [ ] Store processed Markdown documents.

**Expected Output:** Clean, structured Markdown documents that can be used by the RAG pipeline.

## Phase 2: Local LLM Selection and Evaluation

**Objective:** Identify the best locally executable LLM for educational content understanding and generation.

### Primary Model Family: Qwen

We will explore Qwen models available through Hugging Face and evaluate their suitability for our hardware and educational use cases.

### Model Evaluation Criteria

- Model parameters and memory requirements
- Quantization support
- CPU/GPU compatibility
- Context window
- Text comprehension
- Educational explanation quality
- Structured output generation
- Python integration
- Local inference performance

### Implementation Tasks

- [ ] Explore Qwen models on Hugging Face.
- [ ] Compare different model sizes.
- [ ] Experiment with quantized models.
- [ ] Run models locally using Ollama or llama.cpp.
- [ ] Evaluate textbook comprehension.
- [ ] Test grade-specific explanation generation.
- [ ] Compare response quality and inference speed.
- [ ] Select the most suitable local model.

**Expected Output:** A locally hosted LLM capable of understanding textbook content and generating structured educational scripts.

## Phase 3: Embedding Model Integration

**Objective:** Convert textbook content into numerical vector representations for semantic retrieval.

### Concepts to Implement

- Text embeddings
- Sentence embeddings
- Semantic similarity
- Cosine similarity
- Embedding dimensions
- Embedding model comparison

### Implementation Tasks

- [ ] Explore open-source embedding models.
- [ ] Evaluate multilingual embedding models where required.
- [ ] Generate embeddings from textbook chunks.
- [ ] Compare embedding quality.
- [ ] Implement semantic similarity search.
- [ ] Store embeddings with document metadata.
- [ ] Evaluate retrieval accuracy.

**Expected Output:** An embedding pipeline that understands semantic relationships between textbook content and user queries.

## Phase 4: Vector Database Integration – ChromaDB

**Objective:** Store and retrieve textbook embeddings efficiently.

### Technology

ChromaDB

### Implementation Tasks

- [ ] Install and configure ChromaDB.
- [ ] Create grade-wise collections.
- [ ] Create subject-wise collections.
- [ ] Store document embeddings.
- [ ] Store chapter, page and source metadata.
- [ ] Implement vector similarity search.
- [ ] Implement metadata filtering.
- [ ] Support document updates and deletion.
- [ ] Implement persistent vector storage.

### Example Metadata

```python
{
    "grade": "Class 5",
    "subject": "Science",
    "chapter": "Human Body",
    "page": 25,
    "source": "science_textbook.pdf"
}
```

**Expected Output:** A searchable educational knowledge base.

## Phase 5: Advanced Chunking Strategies

**Objective:** Improve retrieval quality by identifying the most effective way to divide textbook content.

### Chunking Techniques to Explore

- Fixed-size chunking
- Recursive character chunking
- Sentence-based chunking
- Paragraph-based chunking
- Semantic chunking
- Parent-child chunking
- Chapter-aware chunking

### Implementation Tasks

- [ ] Implement fixed-size chunking.
- [ ] Experiment with chunk sizes.
- [ ] Experiment with overlapping chunks.
- [ ] Implement recursive chunking.
- [ ] Implement semantic chunking.
- [ ] Preserve chapter and section relationships.
- [ ] Compare retrieval results across strategies.

**Expected Output:** A chunking strategy that preserves educational context and improves retrieval relevance.

## Phase 6: Advanced Retrieval and Reranking

**Objective:** Retrieve the most relevant textbook information and improve the quality of the context passed to the LLM.

### Retrieval Strategies

- Vector similarity search
- Metadata-based filtering
- Hybrid search (keyword + semantic)
- Top-K retrieval
- Query expansion
- Context compression

### Reranking

Explore reranking models to reorder retrieved chunks based on their relevance to the original query.

### Implementation Tasks

- [ ] Implement Top-K retrieval.
- [ ] Experiment with different retrieval sizes.
- [ ] Implement metadata filtering.
- [ ] Explore hybrid retrieval.
- [ ] Integrate a cross-encoder reranker.
- [ ] Compare retrieval before and after reranking.
- [ ] Remove duplicate and irrelevant context.
- [ ] Optimize context passed to the LLM.

**Expected Output:** More relevant textbook context and improved answer grounding.

## Phase 7: Educational Script Generation

**Objective:** Generate educational video scripts based on retrieved textbook knowledge.

### Features

- Grade-specific explanations
- Subject-specific explanations
- Chapter-wise video generation
- Simple language for younger students
- Detailed explanations for higher grades
- Learning objectives
- Examples and analogies
- Scene-by-scene scripts
- Quiz and recap generation

### Implementation Tasks

- [ ] Build prompt templates.
- [ ] Connect the RAG pipeline with Qwen.
- [ ] Generate structured educational scripts.
- [ ] Generate scene descriptions.
- [ ] Generate narration text.
- [ ] Validate generated content against retrieved textbook sources.
- [ ] Maintain grade-appropriate language.

**Expected Output:** Structured, textbook-grounded educational video scripts.

## Phase 8: AI Video Generation Pipeline

**Objective:** Transform educational scripts into engaging videos.

### Proposed Video Generation Components

- Text-to-speech narration
- Scene planning
- Image generation
- Animation generation
- Video generation models
- Subtitle generation
- Background music and audio management
- Video composition and rendering

### Implementation Tasks

- [ ] Convert scripts into individual scenes.
- [ ] Generate scene descriptions.
- [ ] Generate educational illustrations.
- [ ] Integrate text-to-speech.
- [ ] Explore open-source video-generation models.
- [ ] Generate subtitles.
- [ ] Combine narration, images and animations.
- [ ] Render final educational videos.
- [ ] Support video export.

**Expected Output:** Complete educational videos generated from textbook content.

## Phase 9: React-Based User Interface

**Objective:** Build a user-friendly platform to manage textbooks, references and video generation.

### Proposed Frontend Features

- Dashboard
- Upload textbooks and school documents
- Upload PDF, DOCX, Markdown and image files
- Upload existing video references
- Select grade and subject
- Select chapter
- Choose local LLM
- Configure generation parameters
- View document processing status
- Preview generated scripts
- Preview and play generated videos
- Download generated videos
- Manage uploaded documents

### Proposed Technology Stack

- React.js
- TypeScript
- Tailwind CSS
- FastAPI
- Python

**Expected Output:** A complete web application connected to the local AI backend.

---

# 🛠️ Proposed Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | React.js, TypeScript |
| Backend | FastAPI |
| LLM | Qwen / Other Open-source LLMs |
| Model Repository | Hugging Face |
| Local Inference | Ollama / llama.cpp |
| RAG Framework | LangChain / LlamaIndex |
| Embeddings | Sentence Transformers |
| Vector Database | ChromaDB |
| Document Processing | PyMuPDF / Docling |
| OCR | Tesseract / Other OCR models |
| Reranking | Cross-Encoder Models |
| Text-to-Speech | Open-source TTS models |
| Video Generation | Open-source Video Models |
| Video Processing | FFmpeg / MoviePy |
| Version Control | Git and GitHub |

*Technologies are proposed choices and will be finalized after experimentation.*

---

# 📁 Proposed Repository Structure

```text
EduRAG-Studio/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── hooks/
│   └── package.json
│
├── backend/
│   ├── api/
│   ├── config/
│   ├── ingestion/
│   │   ├── pdf_processor.py
│   │   ├── markdown_converter.py
│   │   └── ocr_processor.py
│   │
│   ├── embeddings/
│   │   └── embedding_model.py
│   │
│   ├── vector_store/
│   │   └── chroma_manager.py
│   │
│   ├── chunking/
│   │   └── chunking_strategies.py
│   │
│   ├── retrieval/
│   │   ├── retriever.py
│   │   ├── reranker.py
│   │   └── hybrid_search.py
│   │
│   ├── llm/
│   │   ├── model_loader.py
│   │   └── script_generator.py
│   │
│   ├── video_generation/
│   │   ├── scene_generator.py
│   │   ├── tts.py
│   │   └── video_renderer.py
│   │
│   └── main.py
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── references/
│
├── experiments/
│   ├── model_evaluation/
│   ├── chunking_comparison/
│   ├── embedding_comparison/
│   └── retrieval_evaluation/
│
├── tests/
│
├── docs/
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

# 📊 Performance Evaluation

We will not only focus on implementing the pipeline but also evaluate its quality.

| Component | Evaluation Criteria |
|---|---|
| Document Processing | Extraction accuracy |
| Embeddings | Semantic relevance |
| Chunking | Context preservation |
| Retrieval | Precision@K, Recall@K |
| Reranking | MRR, NDCG |
| LLM | Factual accuracy and groundedness |
| Video Generation | Content alignment and visual quality |
| Overall System | End-to-end generation time |

---

# 🚀 Future Enhancements

- AI-powered question paper generation.
- Automatic quiz generation.
- Interactive AI tutor.
- Textbook-based question answering.
- Multilingual educational video generation.
- Marathi, Hindi and English narration.
- Personalized learning content.
- Automatic chapter summaries.
- Teacher-controlled video editing.
- Student learning analytics.

---

# 🎯 Final Vision

EduRAG-Studio aims to bridge the gap between traditional textbook learning and modern AI-powered visual education.

By combining local LLMs, RAG, vector databases, and video generation technologies, we aim to build an intelligent educational platform that transforms school textbooks into accessible and engaging learning experiences.

**From Textbooks to Intelligent Visual Learning.**

*Built with Python, Local AI, RAG and Open-Source Technologies.*
