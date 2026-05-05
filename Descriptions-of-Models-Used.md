## Descriptions of Models Used

### 🔹 Embedding Model
**all-MiniLM-L6-v2**

A lightweight sentence-transformer model that converts text into dense semantic vectors (embeddings). It captures the meaning of product titles and descriptions so similar items are close in vector space.

**Why this was chosen:**
- Low Model Size
- Fast inference (ideal for AWS Lambda)
- Low memory footprint
- Strong semantic performance for its size
- Widely used and well-tested for retrieval tasks

---

### 🔹 Re-Ranking Model
**cross-encoder/ms-marco-MiniLM-L-6-v2**

A cross-encoder model that takes a query and product pair as input and outputs a relevance score. Unlike embeddings, it jointly evaluates both inputs, leading to more accurate ranking.

**Why it’s used:**
- Low Model Size
- Improves precision after ANN retrieval
- Captures deeper semantic relationships
- Commonly used in production search systems for final ranking


---

### 🔹 Normalization Model  
**Custom-trained model (ESCI Shopping Queries Dataset + Embedding Pipeline)**

This normalization model is part of a custom retrieval pipeline trained using the **Amazon Science ESCI Shopping Queries Dataset** :contentReference[oaicite:0]{index=0}. The dataset contains large-scale query–product pairs annotated with **ESCI labels (Exact, Substitute, Complement, Irrelevant)** and is widely used for semantic product search and ranking research.

---

### 🧠 What the model does

The normalization stage improves embedding quality before similarity search by:

- Reducing high-dimensional sentence embeddings into a compact **384-dimensional vector space**
- Normalizing vectors to unit length for stable similarity scoring
- Enabling efficient cosine similarity computation via dot product
- Improving performance for large-scale **Approximate Nearest Neighbor (ANN)** search

---

### 🏗️ Training approach

The model was trained using a **two-tower retrieval paradigm**, similar to modern recommendation systems:

- Query and product text were independently encoded into dense embeddings
- Training data was derived from the ESCI dataset using query–product relevance labels
- The pipeline follows Amazon-style semantic search and ranking methodologies
- Custom modifications were applied to:
  - Reduce embedding dimensionality (for storage + latency optimization)
  - Improve retrieval efficiency in vector search systems
  - Align embeddings for cosine-based similarity search

---

### 🔧 Pipeline context

This normalization layer sits in the middle of the retrieval pipeline:

`Raw Text → Embedding Model → Normalization Layer → Vector Index (ANN Search)`

It ensures embeddings are:

- Stable across different input lengths  
- Comparable in a shared vector space  
- Optimized for fast similarity search at scale  

---

### 📌 Code reference

Implementation:

https://github.com/EricAsante3/Tier-Creator/tree/main/path-to-your-normalization-code

*(Replace with actual file path, e.g. `/backend/normalization.py`)*
