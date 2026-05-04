## Cloud Deployment Architecture

---

### Online Pipeline (User Query Flow)

<img src="https://raw.githubusercontent.com/EricAsante3/Tier-Creator/main/screenshots/Rec_query_diagram.jpg" width="700"/>

**Flow:**
**User Query → Embedding (384d) → Normalize (384d)**

**Details:**
- User submits a search query through the UI  
- API Gateway routes the request to Lambda  
- Lambda generates a query embedding (384d)  
- ANN search retrieves the most similar product vectors  
- A cross-encoder re-ranks results for higher accuracy  
- Final ranked products are returned to the user  

---

### Offline Pipeline (Product Storage Flow)

<img src="https://raw.githubusercontent.com/EricAsante3/Tier-Creator/main/screenshots/Rec_product_diagram.jpg" width="700"/>


**Flow:**
**Products → Embedding (768d: title embedding + desc embedding) → Normalize (384d) → Store**

**Details:**
- Admins upload product data through an API  
- A Lambda function generates 768-dimensional embeddings  
- Embeddings are reduced and normalized to 384 dimensions  
- Final vectors are stored in S3 for efficient retrieval  

---

## AWS Resources Used
- **Amazon API Gateway** – handles incoming requests  
- **AWS Lambda** – generates embeddings + runs search logic  
- **Amazon S3** – stores and retrieves vector data  
- **Re-Ranking Model (Lambda)** – improves result relevance  

## Architecture Summary
- Fully **serverless (AWS Lambda + API Gateway)**  
- **S3-based vector storage** for scalability  
- **ANN search** enables fast retrieval at scale  
- **Re-ranking layer** improves recommendation quality  

## Key Highlights
- ⚡ Low-latency query pipeline  
- 📈 Scalable to large product catalogs  
- 🧠 Combines retrieval + ranking (industry-standard approach)  
- 💰 Cost-efficient serverless infrastructure  

