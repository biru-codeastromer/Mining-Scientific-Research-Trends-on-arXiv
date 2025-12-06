# Mining Scientific Research Trends on arXiv

A Data Mining End-Semester Project (NST-AGI)

This project analyzes 1 million arXiv research papers (2007–2025) to understand how scientific fields grow, collaborate, and evolve. We combine exploratory data analysis with lightweight machine-learning techniques to uncover patterns in interdisciplinarity, emerging topics, and research similarity.

## Project Overview

This work focuses on:

- Publication growth across decades
- Dominant and emerging research categories
- Evolution of collaboration (authors per paper)
- Interdisciplinary research patterns
- Field-to-field relationships using association rule mining
- Content-based scientific paper recommendation
- Predictive modelling of interdisciplinary behaviour

We use classical but scalable data mining techniques suitable for large datasets.

## Dataset

**Source:** arXiv Metadata OAI Snapshot (Kaggle)
- https://www.kaggle.com/datasets/Cornell-University/arxiv

**Details:**
- Original dataset: ~2.3M records
- Our project uses 1,000,000 sampled records (reservoir sampling)

**Fields used:**
- title
- abstract
- authors
- categories
- update_date

**Engineered features:**
- year, month, decade
- main_category
- author_count_enhanced
- category_list
- is_interdisciplinary

## Repository Structure

```
.
├── notebooks/
│   └── scientific_research_trends_arxiv.ipynb
├── results/
│   ├── decade_growth.png
│   ├── top_categories.png
│   ├── collaboration_trends.png
│   ├── association_rules_sample.csv
└── README.md
```

## How to Run the Project

1. Open the notebook: `notebooks/scientific_research_trends_arxiv.ipynb`
2. Run it on Kaggle or locally (Jupyter/Colab)
3. Ensure the dataset is accessible: `/kaggle/input/arxiv/arxiv-metadata-oai-snapshot.json`
4. Run all cells to:
    - Load + clean data
    - Perform exploratory analysis
    - Generate visualizations
    - Execute mining algorithms
    - Save plots to results/

## Methods & Techniques Used

### 1. Exploratory Data Analysis
- Publication trends by decade
- Top categories over time
- Recent-year category trends
- Collaboration metrics
- Interdisciplinary percentage growth

### 2. Association Rule Mining (Apriori)
- Mined co-occurring subject categories
- Discovered strong inter-field relationships (e.g., math.NA ↔ cs.NA, cs.SY ↔ eess.SY, cs.LG ↔ stat.ML)

### 3. Similar Paper Recommendation (KNN)
- TF–IDF (max 5000 features) on title + abstract
- Cosine similarity using NearestNeighbors
- Retrieves semantically similar research papers

### 4. Author Behaviour Mining (Decision Tree)
- Predicts whether a paper is interdisciplinary
- Features: year, author_count, main_category
- Provides interpretable feature importances

## Key Findings

- AI/ML fields (cs.LG, cs.CV, cs.AI) have exploded in volume
- Physics and math theory fields remain strong pillars (hep-ph, hep-th, quant-ph)
- Interdisciplinary papers are increasing steadily each year
- Association rules highlight strong overlap between CS, math, statistics, and physics
- Simple TF–IDF + KNN delivers surprisingly effective paper similarity retrieval

## Team

- NST-AGI
- Birajit Saikia
- Harikrushn Patel
- Vinayak Mohakud

## License / Usage

This project is for academic and research purposes under ADYPU's Data Mining Course Evaluation.
