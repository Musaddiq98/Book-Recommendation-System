\# 📚 Book Recommendation System



A user-based collaborative filtering book recommendation system built using \*\*Python\*\*, \*\*Pandas\*\*, and \*\*Streamlit\*\*.



---



\## 🚀 Features

\- User–User Collaborative Filtering

\- Personalized book recommendations

\- Interactive Streamlit web interface

\- Fast inference using precomputed prediction matrix

\- Clean, modular architecture



---



\## 🧠 How It Works

1\. User–book interaction data is processed

2\. Similar users are identified using collaborative filtering

3\. Books not yet read by the user are ranked

4\. Top-N recommendations are displayed in the UI



---



\## 🏗️ Project Structure

```

Book recommendation system/

│

├── app.py                          # Streamlit application

├── README.md                       # Project documentation

├── requirements.txt                # Python dependencies

│

├── books.pkl                       # Books metadata

├── popular.pkl                     # Active users list

├── cf\_preds\_df.pkl                 # Collaborative filtering predictions

├── interactions\_train\_indexed\_df.pkl

├── interactions\_full\_indexed\_df.pkl

│

├── Books.csv

├── Ratings.csv

└── Users.csv

```



---



\## 🛠️ Tech Stack

\- Python 3.10+

\- Pandas

\- NumPy

\- Streamlit

\- Pickle



---



\## ▶️ How to Run Locally



```bash

pip install -r requirements.txt

streamlit run app.py

```



---



\## 📌 Future Improvements

\- Add book cover images

\- Add genre-based filtering

\- Improve cold-start recommendations

\- Deploy on Streamlit Cloud



---



\## 👤 Author

\*\*Musaddiq Ahmed\*\*  

Data Analyst | Data Scientist  



