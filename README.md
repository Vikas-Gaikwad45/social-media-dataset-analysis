# Social Media Dataset Analysis 📊

An exploratory data analysis (EDA) project on a social media engagement dataset, performed using Python (Pandas, NumPy, Seaborn, Matplotlib) in a Jupyter Notebook.

## 📌 Project Overview

This project analyzes posts across multiple social media platforms (Twitter, Instagram, Facebook, LinkedIn) to understand:
- Which platform has the highest number of posts
- How posts are distributed by platform and post type
- Which platform/post type drives the highest engagement
- How engagement and engagement rate are distributed
- Monthly trends in engagement
- The relationship between follower count and likes
- The top-performing posts by engagement

## 🗂️ Dataset

The dataset (`social_media_dataset.csv`) contains the following columns:

| Column | Description |
|---|---|
| post_id | Unique identifier for each post |
| platform | Social media platform (Twitter, Instagram, Facebook, LinkedIn) |
| post_type | Type of post (Video, Reel, Article, Text, Image) |
| likes | Number of likes on the post |
| comments | Number of comments on the post |
| shares | Number of shares |
| followers | Number of followers of the account at the time of posting |
| date | Date the post was published |

> ⚠️ Note: Add your `social_media_dataset.csv` file to this repository's root folder before running the notebook. The notebook reads it using a relative path: `pd.read_csv("social_media_dataset.csv")`.

## 🧹 Steps Performed

1. **Data Loading & Inspection** — `head()`, `tail()`, `shape`, `info()`, `describe()`
2. **Data Cleaning** — checked nulls and duplicates, converted `date` to datetime
3. **Feature Engineering** — created `engagement` (likes + comments + shares) and `engagement_rate` (engagement / followers × 100) columns
4. **Exploratory Analysis** — bar charts, pie charts, histograms, scatter plots, and a correlation check between followers and likes
5. **Insights & Conclusion** — summarized key findings at the end of the notebook

## 📈 Key Findings

- **Twitter** has the highest number of posts and the highest total likes.
- **LinkedIn** has the highest total engagement.
- **Image** and **Article** posts are used most frequently; **Article** posts get the most comments.
- Engagement peaks around **October** and dips in **March** and **December**.
- There is **no strong relationship between follower count and likes** — content quality matters more than follower count for driving engagement.
- A small number of posts account for disproportionately high engagement, while most posts see average engagement.

## 🛠️ Tech Stack

- Python 3
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Jupyter Notebook

## 🚀 How to Run

1. Clone this repository
   ```bash
   git clone https://github.com/your-username/social-media-dataset-analysis.git
   cd social-media-dataset-analysis
   ```
2. Install the required libraries
   ```bash
   pip install -r requirements.txt
   ```
3. Add `social_media_dataset.csv` to the project folder
4. Launch Jupyter Notebook
   ```bash
   jupyter notebook
   ```
5. Open `Social_Media_Dataset_Analysis.ipynb` and run all cells

## 📁 Repository Structure

```
social-media-dataset-analysis/
│
├── Social_Media_Dataset_Analysis.ipynb   # Main analysis notebook
├── social_media_dataset.csv              # Dataset (add this yourself)
├── requirements.txt                      # Python dependencies
├── .gitignore
└── README.md
```

## 🙋 Author

Feel free to connect or reach out with feedback or suggestions!
