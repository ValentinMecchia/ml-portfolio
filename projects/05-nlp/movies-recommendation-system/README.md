# Movie Recommendation System – Hybrid NLP Approach

## Problem Statement
This project addresses a content-based recommendation problem focused on suggesting
movies based on textual metadata and free-form user queries.

The objective is to recommend relevant movies by combining:
- Exact matching on names and categories
- Semantic understanding of natural language descriptions

This reflects real-world recommendation scenarios where user inputs vary from
short keywords to descriptive text.

---

## Dataset
The dataset contains metadata for approximately 4,800 movies, including titles,
genres, keywords, cast, directors, and plot descriptions.

Only text-based features relevant to content similarity were retained, while
non-informative fields were excluded.

---

## Approach
A hybrid NLP-based recommendation system was designed using two complementary methods:
- **TF-IDF** for lexical similarity on structured text fields
- **Word embeddings** (spaCy) for semantic similarity on natural language descriptions

Both similarity scores are combined into a single relevance score, balancing
precision on exact matches with semantic flexibility.

The system supports queries based on:
- Movie titles
- Genres
- Cast and directors
- Free-text descriptions

---

## Evaluation
As this is a recommendation and retrieval task, evaluation is performed qualitatively
by analyzing the relevance and diversity of the returned results across different
types of queries.

The focus is on:
- Semantic coherence
- Robustness to varied user input
- Practical usability

---

## Results
The hybrid approach produces more robust recommendations than either method alone:
- TF-IDF improves precision for names and exact terms
- Embeddings enable semantic matching for descriptive queries

The combined system handles both short and long-form queries effectively.

---

## Notebook
- Online version: [Notebook](https://colab.research.google.com/drive/1z-RS61dQZK_glyItRgmrprIE_Iv1RDeC)

---

## Key Takeaways
- Hybrid NLP approaches outperform single-method similarity systems
- Lexical and semantic representations address different user behaviors
- Modular design enables easy extension and experimentation
