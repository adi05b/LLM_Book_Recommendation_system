# 📚 LLM-Based Semantic Book Recommendation System

A production-ready semantic search and recommendation engine powered by **LangChain**, **HuggingFace Transformers**, and **ChromaDB vector embeddings** — processing 5,197 books with natural language queries, zero-shot classification, and emotion-based filtering.

![Demo](preview.jpg)

---

## ✨ Features

- **Semantic Search** — Natural language queries matched against book descriptions using vector embeddings (92% relevance accuracy)
- **Zero-Shot Classification** — DistilRoBERTa pipeline categorizes books without task-specific training
- **Emotion-Based Filtering** — Extracts 7 emotional dimensions per book with 80% sentiment accuracy
- **Personalized Recommendations** — 93.8% author diversity across results
- **Interactive UI** — Real-time Gradio dashboard with sub-15ms average response times

---

## 🏗️ Architecture

```
User Query (Natural Language)
        ↓
  Gradio Web Interface
        ↓
  LangChain Orchestration
        ↓
┌───────────────────────────────┐
│   HuggingFace Transformers    │
│   - Sentence embeddings       │
│   - DistilRoBERTa (zero-shot) │
└───────────────────────────────┘
        ↓
  ChromaDB Vector Store
  (5,197 book embeddings)
        ↓
  Ranked Recommendations
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| LLM Orchestration | LangChain |
| Embeddings & Classification | HuggingFace Transformers |
| Vector Database | ChromaDB |
| Zero-Shot Model | DistilRoBERTa |
| Web Interface | Gradio |
| Data Processing | Python, Pandas |

---

## 📁 Project Structure

```
llm-semantic-book-recommender/
├── gradio-dashboard.py           # Main web application
├── data-exploration.ipynb        # EDA on book dataset
├── sentiment-analysis.ipynb      # Emotion extraction pipeline
├── text-classification.ipynb     # Zero-shot classification
├── vector-search.ipynb           # ChromaDB embedding & search
├── books_cleaned.csv             # Processed dataset
├── books_with_categories.csv     # Category-tagged data
├── books_with_emotions.csv       # Emotion-annotated data
├── tagged_description.txt        # Tagged book descriptions
└── requirements.txt              # Dependencies
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.9+
- pip3

### Step 1 — Clone the repository

```bash
git clone https://github.com/adi05b/LLM_Book_Recommendation_system.git
cd LLM_Book_Recommendation_system
```

### Step 2 — Create a virtual environment (recommended)

```bash
python3 -m venv venv
source venv/bin/activate
```

> On Windows: `venv\Scripts\activate`

### Step 3 — Install dependencies

```bash
pip3 install -r requirements.txt
```

> ⚠️ First install may take 3–5 minutes — downloads HuggingFace model weights (~250MB)

### Step 4 — Run the application

```bash
python3 gradio-dashboard.py
```

### Step 5 — Open in browser

```
http://localhost:7860
```

---

## 🎮 How to Use

1. **Enter a description** of the kind of book you're looking for in plain English
   - Example: *"a mystery novel set in Victorian London"*
   - Example: *"heartwarming story about friendship and loss"*
2. **Select a category** (optional) — filter by genre
3. **Select an emotional tone** (optional) — filter by mood
4. Click **Find Recommendations**

---

## 📊 Model Performance

| Metric | Score |
|---|---|
| Semantic Relevance Accuracy | 92% |
| Sentiment Classification Accuracy | 80% |
| Author Diversity in Results | 93.8% |
| Average Response Time | < 15ms |
| Dataset Size | 5,197 books |

---

## 🔍 How It Works

### 1. Vector Embeddings
Book descriptions are converted to dense vector representations using HuggingFace sentence transformers and stored in ChromaDB for efficient cosine similarity search.

### 2. Zero-Shot Classification
DistilRoBERTa classifies books into categories without any task-specific fine-tuning — enabling flexible, label-free genre categorization.

### 3. Emotion Extraction
A custom NLP pipeline analyzes book descriptions to extract 7 emotional dimensions (joy, sadness, fear, anger, surprise, disgust, anticipation) for mood-based filtering.

### 4. Semantic Search
User queries are embedded in the same vector space as book descriptions. ChromaDB retrieves the top-k most semantically similar books in real time.

---

## 🤝 Contributing

Pull requests welcome. For major changes, open an issue first to discuss what you'd like to change.

---

## 👩‍💻 Author

**Aditi Navnath Bombe**
MS Computer Science, University of Southern California
[GitHub](https://github.com/adi05b) · [LinkedIn](https://www.linkedin.com/in/aditi-bombe)