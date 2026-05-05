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

## Frontend
- Nextjs
- Tailwind CSS
- Framer Motion


## Models Used

- Text Embedding Model: [**all-MiniLM-L6-v2**](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- Normalization Model: **My own Custom-trained model**
- Re-Ranking Model: [**cross-encoder/ms-marco-MiniLM-L-6-v2**](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)

## Key Features

- Semantic search (beyond keyword matching)
- Fast retrieval using ANN
- Improved results accuracy via re-ranking
- Low vector storage with reduced dimensions



## Uploaded Product Dataset In Example

| Product | Description |
|--------|------------|
| Gaming Laptop with RTX 3060 | High performance gaming laptop with NVIDIA RTX 3060 GPU, 16GB RAM |
| Office Laptop with Intel i5 | Lightweight laptop suitable for office work, 8GB RAM, 256GB SSD |
| Gaming Desktop PC | Desktop PC with NVIDIA RTX 4070, 32GB RAM for high-end gaming |
| Ultrabook Laptop | Portable ultrabook with Intel i7, 16GB RAM, ideal for travel |
| Budget Laptop | Affordable laptop for students with 4GB RAM and 128GB SSD |
| Wireless Mouse | Ergonomic wireless mouse with 2.4GHz connectivity and adjustable DPI |
| Mechanical Keyboard | RGB backlit mechanical keyboard with tactile switches for gaming |
| Smartphone 5G | Latest 5G smartphone with AMOLED display and 128GB storage |
| Noise Cancelling Headphones | Over-ear headphones with active noise cancellation and Bluetooth |
| Portable SSD 1TB | Fast USB-C portable SSD with 1TB storage capacity for backups and transfers |
| Gaming Chair | Ergonomic gaming chair with lumbar support and adjustable armrests |
| 4K Monitor | 27-inch 4K UHD monitor with HDR support and 144Hz refresh rate |
| Smartwatch | Waterproof smartwatch with heart rate monitor and GPS tracking |
| Bluetooth Speaker | Portable Bluetooth speaker with deep bass and 12-hour battery life |
| VR Headset | Virtual reality headset compatible with PC and console gaming |
| Router WiFi 6 | High-speed WiFi 6 router with wide coverage and multiple device support |
| Laptop Cooling Pad | USB-powered cooling pad with dual fans for gaming laptops |
| Smart Light Bulb | Color-changing smart light bulb with WiFi control via app |
| External Monitor Stand | Adjustable stand for monitor ergonomics and desk organization |
| Red Running Shoes | Lightweight running shoes with breathable mesh upper |
| Organic Green Tea | Premium organic green tea leaves for a healthy lifestyle |
| Leather Wallet | Genuine leather wallet with multiple card slots |
| Stainless Steel Water Bottle | Reusable water bottle keeping drinks cold for 24 hours |
| Yoga Mat | Non-slip yoga mat for home workouts and fitness routines |
| Ceramic Coffee Mug | 12oz ceramic mug for hot beverages |
| Cotton T-Shirt | Soft cotton T-shirt available in multiple colors |
| Desk Organizer | Multi-compartment organizer for office supplies |
| Throw Blanket | Soft and cozy fleece blanket for living room or bedroom |
| Running Shorts | Breathable athletic shorts for men and women |
| Scented Candles | Set of 4 scented candles with relaxing aromas |
| Board Game | Classic strategy board game for family and friends |
| Bicycle Helmet | Lightweight and adjustable helmet for cycling safety |
| Backpack | Durable backpack with multiple compartments for travel or school |
| Stainless Steel Knife Set | Professional kitchen knife set with wooden block |
| Fitness Resistance Bands | Set of 5 resistance bands for strength training |
| Desk Lamp | LED desk lamp with adjustable brightness and angle |
| Sunglasses | UV-protected stylish sunglasses for outdoor use |
| Cooking Pan | Non-stick frying pan for easy cooking |
| Running Socks | Breathable, cushioned socks for sports activities |
| Notebook | Hardcover notebook for writing and journaling |
| Waterproof Jacket | Lightweight waterproof jacket for rainy days |
| Coffee Grinder | Manual grinder for freshly ground coffee beans |
| Table Lamp | Decorative table lamp with modern design |
| Hiking Boots | Durable and comfortable boots for outdoor hiking |
| Wireless Earplugs | Noise-isolating wireless earplugs for travel or sleep |
| Puzzle Set | 500-piece jigsaw puzzle for adults |
| Cooking Utensil Set | Complete kitchen utensil set for home chefs |
| Notebook Planner | Daily planner notebook for organization |
| Garden Tools Set | Essential tools for home gardening and landscaping |
| Coffee Table | Modern wooden coffee table for living room |
| Bean Bag Chair | Comfortable bean bag chair for relaxing |
| Camping Tent | Waterproof 2-person tent for outdoor camping |
| Wristwatch | Analog wristwatch with leather strap |
| Backyard Hammock | Portable hammock for outdoor relaxation |
| Watercolor Paint Set | Set of 24 watercolor paints for art projects |
| Running Cap | Lightweight cap to keep sun out during running |
| Board Shorts | Quick-dry board shorts for beach or pool |
| Sports Water Bottle | Insulated water bottle for workouts |
| Kitchen Apron | Adjustable apron for cooking and baking |
| Beanie Hat | Warm knitted hat for winter |
| Leather Belt | Durable leather belt for everyday wear |
| Throw Pillow | Decorative pillow for sofa or bed |
| Indoor Plant | Low-maintenance indoor plant for home decor |
| Electric Kettle | Fast-boiling kettle for tea and coffee |
| Travel Mug | Insulated travel mug for hot beverages |
| Camping Backpack | Large backpack for hiking and outdoor trips |
| Yoga Block | Foam block to assist yoga poses and stretches |
| Desk Chair | Ergonomic chair for office or study desk |
| Pet Bed | Soft bed for cats or small dogs |
| Hand Cream | Moisturizing hand cream for daily use |
| Ice Cream Scoop | Stainless steel scoop for ice cream servings |
| iPhone | Latest model iPhone with advanced features and sleek design |
| Android Smartphone | High-end Android smartphone with powerful performance |