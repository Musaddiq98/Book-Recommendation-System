# Book Recommendation System

A user-based collaborative filtering recommendation engine that suggests books based on what similar users have read and liked. Built as a capstone project during my ExcelR Data Science certification.

---

## What This Project Does

With thousands of books available, finding the next good read is hard. This system looks at how a user has rated books in the past, finds other users with similar tastes, and recommends books those similar users enjoyed but the target user hasn't read yet.

The final output is a Streamlit app where you enter a user ID and get back a ranked list of personalised recommendations.

---

## Dataset

The project uses the **Book-Crossing dataset**, which contains:
- ~278,000 users
- ~271,000 books (identified by ISBN)
- ~1.1 million ratings (explicit 1–10 scale, and implicit 0 for no rating)

Because the data is very sparse, the preprocessing step filters down to active users and popular books to make the similarity computation meaningful.

---

## Approach

1. **Data Cleaning** — filtered users with fewer than 200 ratings and books with fewer than 50 ratings to focus on reliable interaction data
2. **Matrix Construction** — built a user–book pivot matrix where each cell is the rating a user gave a book
3. **Similarity Computation** — calculated cosine similarity between users to find the closest neighbours
4. **Recommendation Logic** — for a given user, aggregated ratings from their nearest neighbours, subtracted books already read, and ranked the remainder
5. **Deployment** — wrapped in a Streamlit app for interactive use

---

## Files

| File | Description |
|------|-------------|
| `Book recommendation system user-user.ipynb` | Full notebook: data prep, similarity computation, recommendation logic |
| `app.py` | Streamlit web application |

---

## How to Run

```bash
pip install -r requirements.txt
streamlit run app.py
```

---

## Tech Stack
Python · Pandas · NumPy · Scikit-learn · Streamlit

---

📁 Part of [data-science-portfolio](https://github.com/Musaddiq98/data-science-portfolio)
