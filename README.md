🎬 Movie Recommendation System
📌 Project Overview

This project implements a Movie Recommendation System using the MovieLens 100K dataset.
We explore user-based collaborative filtering, item-based collaborative filtering, and matrix factorization (SVD) to recommend movies that users are likely to enjoy.

📊 Dataset

Source: MovieLens 100K Dataset

Files used:

u.data → User–Item ratings (user_id, item_id, rating, timestamp)

u.item → Movie details (item_id, title, genres, etc.)

Stats:

~100,000 ratings

943 users

1682 movies

Sparsity > 93%

🛠️ Tools & Libraries

Python

Pandas, NumPy

Scikit-learn (cosine similarity, SVD, metrics)

🚀 Steps Performed

Data Loading & Preprocessing

Loaded user ratings and movie details

Built the user–item rating matrix

Created a leave-one-out train/test split (one hidden rating per user for evaluation)

Recommendation Algorithms

User-based Collaborative Filtering:
Computes similarity between users and recommends movies liked by similar users.

Item-based Collaborative Filtering:
Computes similarity between movies and recommends items similar to those a user already rated.

Matrix Factorization (SVD):
Uses latent factors to approximate the user–item matrix and recommend unseen movies.

Evaluation

Metric: Precision@K (did the top-K recommendations include the user’s hidden test item?)

Compared results for User-CF, Item-CF, and SVD.

Recommendation Output

For a given user, recommend the Top-N unseen movies with their titles.

📈 Results (Sample)

Precision@10:

User-CF ≈ 0.35

Item-CF ≈ 0.38

SVD ≈ 0.42

Example Recommendations for User 1 (User-CF):

1. Star Wars (1977)
2. Empire Strikes Back, The (1980)
3. Return of the Jedi (1983)
4. Raiders of the Lost Ark (1981)
5. Silence of the Lambs, The (1991)
...

💡 Business Interpretation

User-CF is simple but effective — it finds similar users to suggest movies.

Item-CF is more stable, since item similarities change less often than user preferences.

SVD captures latent tastes (e.g., action lovers, drama lovers) and performs best in terms of accuracy.

Real-world use cases:

Online streaming platforms (Netflix, Hulu, Prime Video)

Personalized content delivery

Increasing user engagement and watch time

📂 Project Structure
Movie-Recommendation/
│── data/                 # Dataset files (u.data, u.item)
│── notebooks/            # Jupyter Notebook (project steps)
│── README.md             # Project documentation (this file)

🔮 Future Work

Hyperparameter tuning (neighbors, latent factors).

Use implicit feedback methods (ALS, BPR) for scalability.

Deploy as a web app (Flask/Streamlit) for interactive recommendations.

✨ Author: Aasia Bibi