# 🎵 Music NLP Portfolio Project: Uncovering Sentiment & Themes in Top Artists (2017-2024)

## Project Overview

This project uses Natural Language Processing (NLP) techniques to quantitatively analyze the lyrics of **~36,000 top artist songs** released between 2017 and 2024.

The goal is to move beyond surface-level metrics and answer key questions for the music industry, such as: **"What are artists actually singing about?"** and **"Which lyrical themes are associated with the most positive or negative emotional tone?"**

---

## 🛠️ Technical Stack

| Category | Tool/Library | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3 | Main programming environment. |
| **Data Processing**| Pandas, NumPy | Data loading, manipulation, and feature engineering. |
| **NLP** | NLTK (VADER) | Lexicon-based Sentiment Analysis. |
| **Topic Modeling** | Gensim (LDA) | Discovery of latent, recurring themes in lyrics. |
| **Visualization** | Matplotlib, Seaborn, WordCloud | Creating analytical charts and visual reports. |
| **Version Control** | Git & GitHub | Code management and portfolio hosting. |

---

## 📊 Key Findings & Business Insights

The analysis reveals clear patterns linking lyrical content (Topic) to emotional impact (Sentiment):

1.  **The Most Positive Lyrical Theme is Narrative:** The **'Narrative Storytelling'** topic showed the highest average sentiment compound score ($\approx 0.508$).
    * *Insight:* Story-driven songs or those with simpler, descriptive language tend to resonate with a strong positive emotional value.
2.  **Explicit Language Defines the Negative Extreme:** The **'Aggression & Hip-Hop Culture'** topic was, by far, the most negative ($\approx 0.016$), containing words like *"fuck"*, *"bitch"*, and *"shit"*.
    * *Insight:* While this language is highly specific to the Rap/Hip-Hop genre, its average sentiment remains near-neutral on the VADER scale, suggesting these terms are often used in contexts that balance the polarity (e.g., bragging about success vs. conflict).
3.  **Heartbreak is Emotionally Complex:** The **'Romantic Heartbreak & Longing'** topic has a moderately high positive sentiment ($\approx 0.339$) overall.
    * *Insight:* This indicates that songs about heartbreak are not purely sad. They frequently contain themes of resilience, hope, self-discovery, and empowerment (e.g., Kesha's "Praying"), which VADER classifies as positive.

### Topic Sentiment Summary (Top 5)

| Dominant Topic Name | Average Sentiment Compound Score |
| :--- | :--- |
| Narrative Storytelling | 0.5081 |
| Specific Narrative/Character Focus | 0.4181 |
| Seasons, Time & Media | 0.3892 |
| Legal & Professional Life | 0.3831 |
| Metadata/Collaboration (JUNK) | 0.3769 |
| *(... full list available in the notebook)* | |

---

## ⚙️ Methodology & Project Structure

The project was executed following the industry-standard CRISP-DM methodology:

1.  **Data Acquisition:** Downloaded the **Top Artist Songs with Lyrics (2017–2024)** dataset from Kaggle.
2.  **Data Cleaning (Most Critical Step):** Applied a comprehensive $\text{NLP}$ pipeline to the $\approx 36,000$ song lyrics, including: $\text{Lowercasing}$, **$\text{Regex}$ noise removal** (e.g., `[Chorus]`), $\text{Stop Word Removal}$, and **$\text{Lemmatization}$** (using $\text{WordNet}$).
3.  **Modeling:**
    * **Sentiment:** Applied $\text{NLTK}$'s **VADER** lexicon to generate a continuous score (`sentiment_compound`).
    * **Topics:** Trained a **$\text{Gensim}$ $\text{LDA}$ model** with $K=10$ topics, optimizing for Coherence Score.
4.  **Evaluation:** Cross-analyzed the topics and sentiment, grouping songs by their dominant theme to calculate theme-specific emotional value.

### How to Replicate Locally

1.  **Clone the repository:** `git clone [Your GitHub Repo URL]`
2.  **Set up environment:** `python -m venv venv`
3.  **Activate environment:** `.\venv\Scripts\activate` (on Windows)
4.  **Install dependencies:** `pip install -r requirements.txt`
5.  **Run the analysis:** Launch the Jupyter Notebook in VS Code and run the cells sequentially: `notebooks/01_music_nlp_analysis.ipynb`

***

## Final Step: Push to GitHub!

1.  **Add and Commit your files** (including the new `requirements.txt` and the `README.md`).
2.  **Push** to your remote GitHub repository.

Congratulations on completing your project! This is a professional and compelling entry for your data science portfolio.