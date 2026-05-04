# Full-Stack/ML Twin-Tower Recommendation System Web App
## Overview
This web application generates product recommendations using semantic embeddings, vector normalization, approximate nearest neighbor (ANN) search, and cross-encoder re-ranking.


| Screenshot 1 | Screenshot 2 |
|-------------|-------------|
| <img src="https://raw.githubusercontent.com/EricAsante3/Tier-Creator/main/screenshots/image1.png" width="700"/> | <img src="https://raw.githubusercontent.com/EricAsante3/Tier-Creator/main/screenshots/image2.png" width="700"/> |


| Screenshot 3 | Screenshot 4 |
|-------------|-------------|
| <img src="https://raw.githubusercontent.com/EricAsante3/Tier-Creator/main/screenshots/image3.png" width="700"/> | <img src="https://raw.githubusercontent.com/EricAsante3/Tier-Creator/main/screenshots/image4.jpeg" width="700"/> |

---

## Models Used

- Text Embedding Model: [**all-MiniLM-L6-v2**](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- Normalization Model: **My own Custom-trained model**
- Re-Ranking Model: [**cross-encoder/ms-marco-MiniLM-L-6-v2**](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)

## Key Features

- Semantic search (beyond keyword matching)
- Fast retrieval using ANN
- Improved results accuracy via re-ranking
- Low vector storage with reduced dimensions

---