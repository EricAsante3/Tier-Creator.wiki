## Descriptions of Models Used

### 🔹 Embedding Model
**all-MiniLM-L6-v2**

A lightweight sentence-transformer model that converts text into dense semantic vectors (embeddings). It captures the meaning of product titles and descriptions so similar items are close in vector space.

**Why this was chosen:**
- Fast inference (ideal for AWS Lambda)
- Low memory footprint
- Strong semantic performance for its size
- Widely used and well-tested for retrieval tasks

---

### 🔹 Re-Ranking Model
**cross-encoder/ms-marco-MiniLM-L-6-v2**

A cross-encoder model that takes a query and product pair as input and outputs a relevance score. Unlike embeddings, it jointly evaluates both inputs, leading to more accurate ranking.

**Why it’s used:**
- Improves precision after ANN retrieval
- Captures deeper semantic relationships
- Commonly used in production search systems for final ranking


---

### 🔹 Normalization Model
**Custom-trained model**

A custom pipeline that reduces embedding dimensionality (768d → 384d) and applies vector normalization to optimize storage and similarity search performance.

**What it does:**
- Dimensionality reduction to lower storage and latency
- Normalization to enable efficient cosine similarity (via dot product)

**Code:**
[View Implementation](https://github.com/EricAsante3/Tier-Creator/tree/main/path-to-your-normalization-code)

> Replace the link above with your actual file path (e.g., `/backend/normalization.py`)

