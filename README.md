# RAG & Vector Database Demo
### A hands-on classroom demo showing how Retrieval-Augmented Generation works from the ground up

---

## What You Will Learn

By the end of this demo you will understand:

- What an **embedding** is and what it looks like as numbers
- How a **vector database** stores text + metadata + vectors together
- How to **visualise** embeddings in 2D to see meaning clusters
- How **similarity search** works (no keywords — pure geometry)
- How the full **RAG pipeline** works: retrieve → inject → answer

---

## Prerequisites

| Requirement | Details |
|---|---|
| Python | 3.10 or higher |
| OpenAI API Key | Must have access to `text-embedding-ada-002` and a GPT chat model |
| Internet connection | Required for OpenAI API calls |
| DB Browser for SQLite | Optional but recommended — download free at [sqlitebrowser.org](https://sqlitebrowser.org) |

---

## Setup (Do This Once)

### 1. Clone or download the project

```
RAG_VectorDBExample/
├── .env                      ← your API key goes here
├── requirements.txt
├── data/
│   └── sample_documents.py   ← the 20 sample documents
├── 01_what_is_embedding.py
├── 02_store_in_vectordb.py
├── 03_inspect_vectordb.py
├── 04_visualize_embeddings.py
├── 05_query_and_retrieve.py
└── 06_full_rag_pipeline.py
```

### 2. Install dependencies

Open a terminal in the project folder and run:

```bash
pip install -r requirements.txt
```

This installs: `chromadb`, `openai`, `python-dotenv`, `matplotlib`, `scikit-learn`, `numpy`, `pandas`

### 3. Add your OpenAI API key

Open the `.env` file and replace the placeholder:

```
OPENAI_API_KEY=sk-your-key-here
```

> **Important:** Your key must have access to `text-embedding-ada-002`.
> If you get a 403 error, check your OpenAI project model permissions at platform.openai.com.

### 4. Run the scripts in order

```bash
python 01_what_is_embedding.py
python 02_store_in_vectordb.py
python 03_inspect_vectordb.py
python 04_visualize_embeddings.py
python 05_query_and_retrieve.py
python 06_full_rag_pipeline.py
```

> **Always run script 02 before anything else.** It creates the database. If you skip it, scripts 03–06 will fail.

---

## Script-by-Script Guide

---

### Script 01 — What Is an Embedding?
**File:** `01_what_is_embedding.py`

**What it does:**
Sends a sentence to OpenAI and prints the raw vector it gets back.
Then compares similar vs different sentences and shows the cosine similarity score.

**What you will see:**
```
Sentence : 'The cat sat on the mat.'
Dimensions: 1536

First 10 values of the vector:
  [   0]   0.006942
  [   1]  -0.003394
  ...

Similarity(A <-> B) = 0.9393   ← pizza sentence vs pizza sentence (HIGH)
Similarity(A <-> C) = 0.7288   ← pizza sentence vs rockets sentence (LOW)
```

**Key concept:**
> An embedding is just a list of 1536 numbers. Similar meaning = similar numbers. The model has learned to place related concepts close together in this 1536-dimensional space.

---

### Script 02 — Store Documents in Vector DB
**File:** `02_store_in_vectordb.py`

**What it does:**
Embeds all 20 sample documents and stores them in ChromaDB along with their metadata.

**What you will see:**
```
[01/20] Embedding: 'International Space Station'  (Space)
[02/20] Embedding: 'Black Holes'  (Space)
...
[20/20] Embedding: 'GPU Architecture'  (Technology)

✓  Stored 20 documents in ChromaDB

ID       : space_001
Metadata : category=Space, title=International Space Station, source=NASA, year=2023
Embedding dimensions : 1536
```

**Key concept:**
> ChromaDB stores 3 things per document: the ID, the vector (1536 numbers), and the metadata. Think of it as a spreadsheet where one column holds a 1536-number array.

**Where the data is saved:**
```
chroma_db/
├── chroma.sqlite3       ← metadata + text (open with DB Browser for SQLite)
└── <uuid>/
    └── data_level0.bin  ← the actual vectors in binary format
```

---

### Script 03 — Inspect the Vector Database
**File:** `03_inspect_vectordb.py`

**What it does:**
Reads everything out of ChromaDB and displays it in a readable format.
Shows the full vector for one document, a side-by-side comparison of two vectors, and a similarity matrix.

**What you will see:**
```
── Metadata stored with each document ───────────────────
  space_001    International Space Station    Space    NASA    2023
  animal_001   Blue Whale                     Animals  WWF     2022
  ...

── Similarity matrix ─────────────────────────────────────
            Space   Animal   Cook    Tech
  Space     1.0000  0.7285   0.6920  0.6892
  Animal    0.7285  1.0000   0.6691  0.6856
  Cook      0.6920  0.6691   1.0000  0.7222
  Tech      0.6892  0.6856   0.7222  1.0000
```

**Key concept:**
> The diagonal is always 1.0 (a document is identical to itself). Same-topic documents score higher with each other than cross-topic documents. This is the foundation of how retrieval works.

---

### Script 04 — Visualise Embeddings in 2D
**File:** `04_visualize_embeddings.py`

**What it does:**
Takes all 1536-dimensional vectors, compresses them to 2D using PCA, and plots them — colour-coded by category.

**What you will see:**

A matplotlib window with two plots:
- Left: every document labelled with its title
- Right: cluster view showing the 4 topic groups with shaded areas

A PNG file `embedding_clusters.png` is also saved to the project folder.

**Key concept:**
> We can't visualise 1536 dimensions directly, so PCA squashes them to 2D while preserving relative distances. Documents about the same topic cluster together — this is exactly why vector search works. When you ask a question, its vector lands near the relevant cluster.

> **Note:** PCA explains ~24% of the variance in 2D. The clusters are real but the 2D view is a simplification.

---

### Script 05 — Query & Retrieve
**File:** `05_query_and_retrieve.py`

**What it does:**
Takes a natural language question, embeds it, and searches ChromaDB for the 3 most similar documents.
Shows the distance scores so you can see how confident the retrieval is.

**What you will see:**
```
QUERY: How does bread rise when baking?

Step 1 — Embedding the query...
  Query vector: [0.03241, -0.01565, ...] (1536 dims)

Step 2 — Searching for top 3 nearest neighbours...

  Rank #1  ──────────────────────────────────────
    Title       : Science of Baking
    Category    : Cooking
    Distance    : 0.239  (lower = closer)
    Similarity  : 0.807  ████████████████████████
```

After the demo queries, you can type your own question.

**Key concept:**
> There is no keyword matching happening here. The query "bread rise baking" retrieves the baking document because their vectors are geometrically close — not because the words match. Type "leavening agents" or "gluten structure" and it still finds the baking document.

---

### Script 06 — Full RAG Pipeline
**File:** `06_full_rag_pipeline.py`

**What it does:**
The complete end-to-end RAG flow. For each question it shows:
1. Which documents were retrieved from the vector DB
2. The answer **without RAG** (GPT answering from memory alone)
3. The answer **with RAG** (GPT constrained to retrieved documents only)

**What you will see:**
```
QUESTION: How fast can cheetahs run and how is that possible?

── Step 3: Answer WITHOUT RAG ────────────────────────────
  Cheetahs can reach 60–70 mph... [detailed response from GPT training data]

── Step 4: Answer WITH RAG ───────────────────────────────
  Cheetahs can run at 120 km/h in short bursts, accelerating
  from 0 to 100 km/h in three seconds. [grounded in our document]
```

**Key concept:**
> Without RAG, GPT answers from its training data — which may be outdated, wrong, or hallucinated. With RAG, GPT is forced to answer only from the retrieved documents. This makes answers traceable, updatable without retraining, and grounded in your specific data.

---

## The Sample Data

The 20 documents span 4 clearly different topics so the clustering visualisation is obvious:

| Category | Documents |
|---|---|
| Space | International Space Station, Black Holes, Mars Exploration, The Big Bang, Solar System |
| Animals | Blue Whale, Honeybees, Dolphins, Emperor Penguins, Cheetah |
| Cooking | Maillard Reaction, Pasta Making, Fermentation, Science of Baking, Knife Techniques |
| Technology | Machine Learning, Blockchain, Quantum Computing, Internet Protocols, GPU Architecture |

> **Note:** The document text was written for demo purposes. The `source` and `year` metadata fields are illustrative — they demonstrate how metadata works, not real citations.

To use your own documents, edit `data/sample_documents.py` and follow the same structure:
```python
{
    "id":       "unique_id",
    "text":     "Your document text here.",
    "metadata": {"title": "...", "category": "...", "source": "...", "year": 2024}
}
```

---

## Where Is the Vector DB Stored?

After running script 02, a `chroma_db/` folder appears in your project:

```
chroma_db/
├── chroma.sqlite3            ← Open this with DB Browser for SQLite
└── <uuid>/
    ├── data_level0.bin       ← HNSW vector index (binary)
    ├── header.bin
    ├── length.bin
    └── link_lists.bin
```

**To explore the database visually:**
1. Download **DB Browser for SQLite** from [sqlitebrowser.org](https://sqlitebrowser.org) (free)
2. Open `chroma_db/chroma.sqlite3`
3. Browse the tables — you will see your document text and metadata stored as rows

The `.bin` files contain the actual vectors stored as an **HNSW graph** (Hierarchical Navigable Small World) — a data structure optimised for fast nearest-neighbour search across millions of vectors.

---

## Common Errors

| Error | Cause | Fix |
|---|---|---|
| `403 model_not_found` for embedding model | Your OpenAI project does not have embedding access | Go to platform.openai.com → project settings → enable the model |
| `403 model_not_found` for GPT model | Your project does not have that chat model | Check `client.models.list()` and use a model from the list |
| `collection not found` | Script 02 has not been run yet | Run `02_store_in_vectordb.py` first |
| `UnicodeEncodeError` | Windows terminal encoding | Scripts include `sys.stdout.reconfigure(encoding="utf-8")` — this is already handled |
| `EOFError: EOF when reading a line` | Running script 06 non-interactively | Normal — only happens when piping input. Run normally in terminal |

---

## Instructor Notes

### Suggested Classroom Flow (60–90 min)

| Time | Activity |
|---|---|
| 0–10 min | Explain what RAG is and why it exists. Draw the pipeline on the board: Document → Embed → Store → Query → Retrieve → Inject → Answer |
| 10–20 min | Run **Script 01** live. Ask students: "What do these numbers mean?" Key point: meaning is encoded as geometry |
| 20–30 min | Run **Script 02** live. Show the ChromaDB folder appearing. Open `chroma.sqlite3` in DB Browser |
| 30–40 min | Run **Script 03** live. Walk through the similarity matrix. Ask: "Why is the diagonal 1.0?" |
| 40–50 min | Run **Script 04** live. The 2D cluster plot is the visual payoff — students can *see* why retrieval works |
| 50–65 min | Run **Script 05** live. Let students call out questions to type in. Show that unrelated queries return low similarity scores |
| 65–80 min | Run **Script 06** live. The without-RAG vs with-RAG comparison is the main takeaway |
| 80–90 min | Discussion / Q&A |

### Key Teaching Points Per Script

**Script 01**
- An embedding is not magic — it is just numbers
- The model was trained so that similar meaning → similar numbers
- Cosine similarity measures the angle between two vectors, not the distance

**Script 02**
- ChromaDB is a local database — no cloud, no server needed for this demo
- Every document becomes: ID + vector + metadata + original text
- Metadata travels with the vector so you always know where a result came from

**Script 03**
- The similarity matrix shows that cross-topic similarity (~0.69) is lower than same-topic similarity (~0.79+)
- This gap is what makes retrieval possible
- A vector DB is essentially doing this comparison for every stored document every time you query

**Script 04**
- PCA is just a way to squash high dimensions to 2D for humans to see
- The clusters exist in 1536D — PCA reveals them, it does not create them
- In production, you never visualise — the DB does the geometry internally

**Script 05**
- Emphasise: no keywords, no fuzzy matching, no Boolean logic — pure vector geometry
- Ask students to try trick queries: synonyms, different languages, paraphrases
- Show that a very off-topic query returns low similarity scores for all documents

**Script 06**
- Without RAG: GPT uses training data — may hallucinate, may be outdated
- With RAG: GPT is constrained to retrieved context — answers are grounded and traceable
- RAG does not make GPT smarter — it gives GPT better information to work with
- This is how tools like ChatGPT with web search, GitHub Copilot, and enterprise AI assistants work

### Discussion Questions for Students

1. What happens if two documents are very similar — will retrieval always return the right one?
2. If you update a document, what do you need to do to the vector DB?
3. Why do we split long documents into chunks before embedding?
4. What are the limits of RAG? When would it fail?
5. How is this different from a traditional search engine (like Elasticsearch)?
6. What would happen if you used a different embedding model to query a DB built with another model?

### Extension Ideas

- Replace `sample_documents.py` with your own course notes and ask it questions about the syllabus
- Add more documents and watch the clusters change in the visualisation
- Try filtering by metadata in the query (e.g. only retrieve documents from a specific category)
- Compare the quality of answers when you retrieve 1, 3, or 10 chunks

---

## Architecture Summary

```
YOUR DOCUMENTS
     │
     ▼
  OpenAI API
  text-embedding-ada-002
  (turns text into 1536 numbers)
     │
     ▼
  ChromaDB  (local)
  ┌─────────────────────────────────┐
  │  ID  │  Vector (1536)  │  Meta  │
  │  ID  │  Vector (1536)  │  Meta  │
  │  ...                           │
  └─────────────────────────────────┘
     │
     ▼  (at query time)
  Your Question
     │ embed
     ▼
  Query Vector  ──────► cosine distance to every stored vector
                              │
                              ▼
                         Top 3 matches
                              │
                              ▼
                   Inject into GPT prompt
                              │
                              ▼
                      Grounded Answer
```
