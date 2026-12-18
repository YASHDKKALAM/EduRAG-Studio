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

### A. Ingestion flow (offline)

```mermaid
flowchart TD
    A[React Frontend] --> B[Document Upload]
    B --> C[PDF / DOCX / MD / Images]
    C --> D[Document Processing + OCR]
    D --> E[Markdown + Metadata]
    E --> F[Clean and Normalize]
    F --> G[Hybrid Chunking]
    G --> G1[Level 1: Document / Chapter records<br/>summary + labels]
    G --> G2[Level 2: Chunks<br/>label header + text]
    G1 --> H[Embeddings + BM25 index]
    G2 --> H
    H --> I[(ChromaDB + keyword index)]
```

### B. Generation flow (agent pipeline)

```mermaid
flowchart TD
    U[User request] --> ORC[Orchestrator Agent]
    ORC -->|suggest_ideas| IDEA[Idea Suggester Agent]
    ORC -->|generate_video| RET[Retrieval Agent]
    IDEA --> RET
    IDEA -->|ideas| UI1{{Human picks idea}}
    UI1 --> RET
    RET --> SCR[Script Writer Agent]
    SCR --> QA1[QA and Safety Agent]
    QA1 --> UI2{{Human approves script}}
    UI2 --> SCN[Scene Planner Agent]
    SCN --> IMG[Image Generator Agent]
    SCN --> CLP[Clip Generator Agent]
    SCN --> AS[Audio Sample Agent]
    AS --> AUD[Audio Generator Agent]
    IMG --> MRG[A/V Merger Agent]
    CLP --> MRG
    AUD --> MRG
    MRG --> OUT[Video Output Agent]
    OUT --> QA2[QA and Safety Agent]
    QA2 --> UI3{{Human final review}}
    UI3 --> DONE[Final Educational Video]
```

Every agent is a folder under [`agents/`](agents/) holding its own instructions (`AGENT.md`), config and I/O schemas. When the orchestrator calls an agent, the loader picks up those files and the agent behaves as instructed. See [Agent Workflow](#-agent-workflow).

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

## Phase 5: Hybrid Chunking and Labelled Chunks

**Objective:** Retrieve with the relevance of the **entire document** *and* the precision of **individual chunks**, and make sure every chunk carries its own context.

### Why hybrid

- Chunks alone lose context ("Exercise 3.2, Q4" means nothing without its chapter/grade/subject).
- Whole documents alone are too large and too vague for a small local LLM.
- So we index **two levels** and score them together.

### Two-level index

| Level | Unit | What is embedded | Purpose |
|---|---|---|---|
| L1 – Document / Chapter | One record per textbook chapter | LLM-written summary + labels + heading list | Answers "which chapters are relevant overall?" |
| L2 – Chunk | Section / paragraph / problem (200–500 tokens, 10–15% overlap) | **Label header + chunk text** | Answers "which exact passages / problems?" |

Chunking rules: split on headings first (chapter → section → sub-section), then paragraph, then recursive character split only if still too large. Worked examples, definitions and exercises are kept as whole chunks (never split mid-problem). Every chunk stores its `parent_id` (chapter record) and `prev_id` / `next_id` for neighbour expansion.

### Chunk labels (contextual header)

Each chunk is stored and embedded with a header so its context travels with it:

```text
[Grade 6 > Mathematics > Ch 3 Playing with Numbers > 3.2 Factors and Multiples]
[type: worked_example | difficulty: easy | tags: factors, multiples, LCM | page: 45]
<chunk text...>
```

```json
{
  "chunk_id": "g6-math-ch3-s3.2-c07",
  "parent_id": "g6-math-ch3",
  "grade": "Class 6",
  "subject": "Mathematics",
  "chapter": "Playing with Numbers",
  "section": "Factors and Multiples",
  "content_type": "worked_example",
  "difficulty": "easy",
  "topic_tags": ["factors", "multiples", "LCM"],
  "prerequisites": ["multiplication tables"],
  "page": 45,
  "source": "class6_math.pdf",
  "has_figure": false
}
```

`content_type` values: `concept`, `definition`, `worked_example`, `exercise`, `activity`, `summary`, `figure_caption`. Labels are produced at ingestion by the LLM + heading rules and are used for **metadata filtering, keyword boosts and ranking**.

### Hybrid scoring

1. Run **BM25 (keyword) + dense (embedding)** at L1 and at L2.
2. Fuse each with **Reciprocal Rank Fusion (RRF)**.
3. `final_chunk_score = 0.7 * chunk_RRF + 0.3 * parent_doc_RRF` (weights tunable in `experiments/retrieval_evaluation`).
4. Expand top chunks with parent summary and `prev/next` neighbours (parent-child retrieval).

### Implementation Tasks

- [ ] Implement heading-aware splitter (chapter → section → paragraph).
- [ ] Generate L1 chapter summaries and labels.
- [ ] Generate L2 chunk labels (grade, subject, chapter, section, type, difficulty, tags).
- [ ] Prepend label header before embedding; store raw text separately for display.
- [ ] Build BM25 index alongside ChromaDB.
- [ ] Implement RRF fusion and parent-boosted scoring.
- [ ] Implement neighbour / parent expansion.
- [ ] Compare against fixed-size, recursive and semantic baselines.

**Expected Output:** A two-level, labelled index where every chunk is self-describing and document-level relevance influences chunk ranking.

## Phase 6: Advanced Retrieval Pipeline

**Objective:** Retrieve the most relevant, diverse and grounded context within the LLM's context budget.

### Retrieval pipeline (in order)

| # | Step | Purpose |
|---|---|---|
| 1 | **Query understanding** – intent classification (`suggest_ideas`, `generate_video`, `answer`) | Route to the right agent |
| 2 | **Filter extraction** – "6th class math" → `grade=Class 6`, `subject=Mathematics` | Hard metadata filter, avoids cross-grade leakage |
| 3 | **Query rewrite / expansion** – synonyms, multi-query, optional HyDE | Improve recall for vague queries |
| 4 | **L1 hybrid search** – BM25 + dense → RRF | Find relevant chapters |
| 5 | **L2 hybrid search** inside top chapters | Find relevant chunks |
| 6 | **Parent-boosted fusion** | Combine doc and chunk relevance |
| 7 | **Reranking** – cross-encoder | Fine-grained relevance |
| 8 | **MMR diversification** | Avoid 10 chunks about the same topic |
| 9 | **De-duplication** | Remove near-duplicate chunks |
| 10 | **Parent / neighbour expansion** | Restore surrounding context |
| 11 | **Context compression** | Trim to what the question needs |
| 12 | **Token-budgeted packing** | Fit the agent's context limit (see [Context Limits](#-context-and-memory-limits)) |
| 13 | **Citation + groundedness check** | Every claim maps to a chunk id |
| 14 | **Cache + feedback logging** | Reuse results, learn from approvals/rejections |

### Implementation Tasks

- [ ] Implement intent classifier and filter extractor.
- [ ] Implement multi-query rewrite (and HyDE as an experiment).
- [ ] Implement hybrid search at both levels with RRF.
- [ ] Integrate a cross-encoder reranker.
- [ ] Implement MMR and near-duplicate removal.
- [ ] Implement parent/neighbour expansion and context compression.
- [ ] Implement token-budget packer.
- [ ] Implement citation tracking and groundedness check.
- [ ] Compare retrieval before/after each step (Precision@K, Recall@K, MRR, NDCG).

**Expected Output:** Relevant, diverse, citation-ready textbook context that always fits the agent's budget.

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

- Scene planning
- Image generation
- Clip (short animation) generation
- Audio samples (voice / music preview) and final audio generation
- Text-to-speech narration
- Video generation models
- Subtitle generation
- Background music and audio management
- Audio + video merging and final rendering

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

## Phase 9: Video Idea Suggestion

**Objective:** Let a user ask *"Suggest video ideas about 6th class math"* and get ranked, textbook-grounded ideas. See [Video Idea Suggestion Flow](#-video-idea-suggestion-flow).

### Implementation Tasks

- [ ] Intent classifier for `suggest_ideas`.
- [ ] Grade / subject / topic filter extraction.
- [ ] Topic clustering of retrieved chunks into candidate ideas.
- [ ] Registry of already-generated videos to avoid duplicates.
- [ ] Idea scoring (relevance, coverage, difficulty fit, "visualizability").
- [ ] Idea cards with title, hook, learning objective, source citations.
- [ ] Feedback loop: accepted / rejected ideas improve future ranking.

**Expected Output:** Top-N video ideas for any grade/subject query, each linked to textbook sources.

## Phase 10: Agent Orchestration

**Objective:** Run script, image, clip, audio and merge steps as independent agents coordinated by an orchestrator. See [Agent Workflow](#-agent-workflow).

### Implementation Tasks

- [ ] Agent loader: read `agents/<name>/AGENT.md` + `config.yaml` + shared guardrails at call time.
- [ ] JSON schema validation of every agent's input and output.
- [ ] Orchestrator state machine with retries, timeouts and resume.
- [ ] Parallel branches for image / clip / audio generation.
- [ ] Human approval gates (idea, script, final video).
- [ ] Job queue and status API.
- [ ] Per-agent context budgeting and memory.
- [ ] GPU/VRAM scheduler (one heavy model loaded at a time).

**Expected Output:** A resumable, observable, multi-agent pipeline from request to final video.

## Phase 11: React-Based User Interface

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

# 🤖 Agent Workflow

Each agent lives in its own folder under [`agents/`](agents/) with instructions that are **loaded when the agent is called**:

```text
agents/<agent>/
├── AGENT.md        # role, step-by-step instructions, rules, output contract
├── config.yaml     # model, temperature, context budget, tools, retries
└── schemas/        # input.json / output.json (validated on every call)
```

On every call the loader concatenates `agents/_shared/guardrails.md` + `AGENT.md` + the `config.yaml` limits into the system prompt and validates input/output against the schemas. Change behaviour by editing the markdown, not the code.

| Agent | Responsibility | Input → Output | Typical tool / model |
|---|---|---|---|
| `orchestrator` | Routes the request, runs the state machine, handles retries and approvals | user request → job plan + status | Qwen (small), Python |
| `idea_suggester` | Suggests ranked video ideas from retrieved textbook content | query + retrieved context → idea cards | Qwen |
| `retrieval` | Runs the hybrid retrieval pipeline | query + filters → packed, cited context | ChromaDB, BM25, reranker |
| `script_writer` | Writes grade-appropriate script with narration and scene hints | idea + context → script JSON | Qwen |
| `scene_planner` | Splits script into timed scenes with visual + audio prompts | script → scene list | Qwen |
| `image_generator` | Generates illustrations / diagrams per scene | image prompts → PNG files | Stable Diffusion / FLUX |
| `clip_generator` | Generates short animated clips per scene | scene + image → MP4 clips | open-source video model |
| `audio_sample` | Produces short voice / music samples for approval | voice + music options → samples | TTS, music model |
| `audio_generator` | Generates final narration (and music bed) per scene | narration text + chosen voice → WAV | Piper / Coqui / XTTS |
| `av_merger` | Aligns audio, clips, images and subtitles | assets + timeline → merged video | FFmpeg / MoviePy |
| `video_output` | Final render, encoding, thumbnail, export | merged video → deliverable files | FFmpeg |
| `qa_safety` | Checks groundedness, age-appropriateness and A/V quality | script or video → pass / fail + issues | Qwen, rules, FFprobe |

### Handoff rules

- Agents talk **only through JSON contracts** (the schemas); no free-text handoffs.
- Assets (images, clips, audio) are written to `assets/<job_id>/` and passed by path.
- Three **human gates**: pick idea → approve script → approve final video.
- A failed agent is retried (max 2), then the orchestrator falls back (e.g. still image + Ken Burns instead of a generated clip) or pauses for the user.

---

# 💡 Video Idea Suggestion Flow

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant R as Retrieval Agent
    participant I as Idea Suggester
    participant M as Memory (video registry)
    U->>O: "Suggest video ideas about 6th class math"
    O->>O: Classify intent = suggest_ideas<br/>Extract grade=6, subject=Mathematics
    O->>R: query + filters
    R->>R: L1 search (chapters) then L2 search (chunks)<br/>RRF + parent boost + rerank + MMR
    R-->>I: Top chapters + top chunks (labelled, cited)
    I->>M: Already-generated videos?
    M-->>I: Existing titles / topics
    I->>I: Cluster by topic, drop duplicates,<br/>score and rank
    I-->>U: Top-N idea cards with sources
    U->>O: Picks idea #2
    O->>R: Fetch full context for the chosen idea
    Note over O: Continues with Script Writer agent
```

### How ranking works

1. **Filter first** – `grade=Class 6` and `subject=Mathematics` are hard filters, so Class 7 algebra never appears.
2. **Document level** – rank the chapters of the Class 6 maths book against the request (chapter summaries + labels).
3. **Chunk level** – inside the best chapters, find chunks labelled `worked_example`, `exercise`, `activity`, `concept`.
4. **Cluster** chunks by `topic_tags` → each cluster is a candidate idea.
5. **Score** = relevance (35%) + chapter importance / coverage (20%) + visualizability (20%) + difficulty fit (15%) + novelty vs existing videos (10%).
6. **Return** top N (default 5) idea cards: title, hook, learning objective, suggested length, source chunk ids.

### Worked example

**Request:** `Suggest video idea about 6th class math`

**Parsed query**

```json
{ "intent": "suggest_ideas", "grade": "Class 6", "subject": "Mathematics", "topic": null, "n": 5 }
```

**Level 1 – chapter hits (whole-document relevance)**

| Rank | Chapter | Why |
|---|---|---|
| 1 | Ch 3 Playing with Numbers | Strong summary match, many worked examples |
| 2 | Ch 7 Fractions | Visual-friendly, many exercises |
| 3 | Ch 5 Understanding Elementary Shapes | High visualizability |
| 4 | Ch 9 Data Handling | Real-life activities |

**Level 2 – chunk hits (labelled)**

```text
[Grade 6 > Mathematics > Ch 7 Fractions > 7.3 Equivalent Fractions] [type: worked_example | easy | tags: equivalent fractions]
[Grade 6 > Mathematics > Ch 3 Playing with Numbers > 3.4 Prime Factorisation] [type: concept | medium | tags: primes, factor tree]
[Grade 6 > Mathematics > Ch 9 Data Handling > 9.2 Pictographs] [type: activity | easy | tags: pictograph]
```

**Output (top results)**

| # | Idea | Learning objective | Sources |
|---|---|---|---|
| 1 | *Pizza Slices: Equivalent Fractions* | Recognise equal fractions with different numerators | Ch 7 §7.3 (p.112) |
| 2 | *Factor Trees: Breaking Numbers Apart* | Build prime factorisations | Ch 3 §3.4 (p.52) |
| 3 | *Shapes Around Us* | Identify angles, lines and polygons in daily life | Ch 5 §5.1–5.3 |
| 4 | *Reading Pictographs* | Read and draw simple pictographs | Ch 9 §9.2 |
| 5 | *Fun with Multiples and Factors* | Use factors and multiples to solve puzzles | Ch 3 §3.2 |

Asking for *"6th class math problems"* shifts the chunk filter toward `content_type in [exercise, worked_example]`; asking for *"6th class science"* swaps the subject filter, nothing else changes.

---

# 🧠 Context and Memory Limits

Local models have small windows, so every agent gets a **token budget** (defined per agent in `config.yaml`, defaults in `agents/_shared/context_budget.yaml`). The table assumes a 16k-token model; scale proportionally for 8k / 32k.

| Agent | Instructions | Retrieved context | Memory / prior state | Output | Max chunks |
|---|---|---|---|---|---|
| `orchestrator` | 1.0k | – | 1.5k | 0.5k | – |
| `idea_suggester` | 1.0k | 6k | 1.5k | 1.5k | 15 |
| `retrieval` | 0.5k | (query only) | 0.5k | 0.5k | top-50 → rerank → 8 |
| `script_writer` | 1.5k | 6k | 2k | 3k | 8 |
| `scene_planner` | 1.2k | – (script only, 3k) | 1k | 3k | – |
| `image_generator` / `clip_generator` | 0.8k | – | scene + style guide 1k | 0.5k | – |
| `audio_sample` / `audio_generator` | 0.6k | – | voice profile 0.5k | per-scene text only | – |
| `av_merger` / `video_output` | 0.6k | – | timeline JSON 2k | 0.5k | – |
| `qa_safety` | 1k | cited chunks 4k | script / report 3k | 1k | 8 |

### Memory layers

| Layer | Holds | Storage | Lifetime |
|---|---|---|---|
| Run state | Job plan, step outputs, asset paths | SQLite / JSON in `assets/<job_id>/` | One job |
| Short-term | Rolling summary of the conversation | In prompt (≤ 1.5k tokens) | One session |
| Long-term | Preferences (voice, style, language), accepted / rejected ideas | SQLite + ChromaDB collection `user_memory` | Persistent |
| Video registry | Titles, topics, source chunk ids of generated videos | SQLite | Persistent |

### Rules

- **Pass references, not content**: agents receive asset paths and ids, never raw images/audio/video.
- **Long scripts are processed scene by scene** with a rolling summary instead of the full script.
- Prefer **compressed context** over dropping chunks; drop lowest-ranked chunks first when over budget.
- Hard-fail with a clear error if the instructions alone exceed 40% of the window.
- **GPU scheduling:** load one heavy model (LLM, image, video, TTS) at a time and unload before the next stage; cache generated assets by prompt hash.

---

# 🧩 Additional Components (Previously Missing)

| Area | What we add |
|---|---|
| Child safety & moderation | `qa_safety` agent, banned-content rules, age-appropriate language check for scripts, images and clips |
| Groundedness | Every script fact cites a chunk id; unsupported claims are flagged |
| Human review gates | Idea, script and final-video approval in the UI |
| Job queue & status | Background workers (Celery/RQ or asyncio), progress API, retry and resume |
| Asset store & versioning | `assets/<job_id>/` with manifest; script and video versions |
| Error handling & fallbacks | Retries, still-image fallback when clip generation fails, TTS fallback voice |
| Observability | Structured logs, per-agent latency / token metrics, trace id per job |
| Caching | Embedding, retrieval and asset caches (prompt-hash keyed) |
| Configuration | `.env`, per-agent `config.yaml`, model registry |
| Accessibility | Subtitles (SRT/VTT), readable fonts, audio descriptions |
| Language support | English, Hindi, Marathi narration and subtitles |
| Licensing & copyright | Track textbook and model licences; keep generated content for internal / permitted use |
| Style consistency | Per-video style guide (palette, character, font) shared by image and clip agents |
| Evaluation | Idea relevance, groundedness, A/V sync, visual-text alignment (see [Performance Evaluation](#-performance-evaluation)) |
| Testing & CI | Unit tests per module, schema tests for each agent, GitHub Actions |
| Deployment | Docker Compose (backend, frontend, ChromaDB, Ollama) |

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
| Keyword Search | BM25 (rank_bm25 / Whoosh) |
| Reranking | Cross-Encoder Models |
| Image Generation | Stable Diffusion / FLUX (open-source) |
| Job Queue | Celery / RQ or asyncio |
| Deployment | Docker Compose |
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
│   │   ├── chunking_strategies.py
│   │   ├── hybrid_chunker.py        # L1 chapter + L2 labelled chunks
│   │   └── chunk_labeler.py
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
│   ├── agents/                      # runtime for agents/ instructions
│   │   ├── loader.py                # reads AGENT.md + config.yaml + guardrails
│   │   ├── orchestrator.py
│   │   ├── memory.py
│   │   └── context_budget.py
│   │
│   ├── jobs/                        # queue, status, retries
│   ├── video_generation/
│   │   ├── scene_generator.py
│   │   ├── image_gen.py
│   │   ├── clip_gen.py
│   │   ├── tts.py
│   │   ├── av_merger.py
│   │   └── video_renderer.py
│   │
│   └── main.py
│
├── agents/                          # one folder per agent (instructions, config, schemas)
│   ├── README.md
│   ├── _shared/
│   ├── orchestrator/  idea_suggester/  retrieval/  script_writer/
│   ├── scene_planner/  image_generator/  clip_generator/
│   ├── audio_sample/  audio_generator/  av_merger/
│   └── video_output/  qa_safety/
│
├── assets/                          # generated per job: assets/<job_id>/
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
| Idea Suggestion | Relevance, grade fit, novelty, acceptance rate |
| Groundedness | % of script claims backed by a cited chunk |
| Video Generation | Content alignment and visual quality |
| Audio/Video Merge | A/V sync drift (ms), subtitle alignment |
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
