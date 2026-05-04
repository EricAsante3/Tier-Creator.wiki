
## System Flow

Offline:
Products → Embedding (768d) → Normalize (384d) → Store

Online:
User Query → Embedding (384d) → Normalize (384d)
           → ANN Search
           → Re-Rank (Cross-Encoder)
           → Return Result Products