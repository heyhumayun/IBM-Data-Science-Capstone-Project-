# SpaceX Falcon 9 Landing Prediction & Cost Analysis

This project focuses on predicting the success of Falcon 9 first-stage landings to estimate launch costs. Since SpaceX's primary competitive advantage is the reusability of its rockets, being able to predict a successful landing is key to understanding the economics of the commercial space industry.

## Project Overview

While traditional space agencies spend upwards of $165M per launch, SpaceX advertises the Falcon 9 at $62M. Much of this efficiency comes from reusing the first stage. This analysis uses public data and machine learning to determine the likelihood of a successful recovery.

## Core Objectives

- **Feature Influence:** How do factors like payload mass, orbit type, and launch site correlate with landing success?
- **Trend Analysis:** Has the success rate improved significantly as the Falcon 9 program matured?
- **Predictive Modeling:** Which classification algorithm (SVM, Trees, or Logistic Regression) most accurately predicts a successful landing?

## Technical Workflow

### Phase 1: Data Acquisition

- **REST API:** Integrated SpaceX API to pull historical launch data.
- **Web Scraping:** Scraped Wikipedia tables using BeautifulSoup to supplement missing core details.

### Phase 2: Data Engineering & EDA

- **Wrangling:** Handled null values for landing outcomes and formatted categorical variables.
- **Preprocessing:** Applied One-Hot Encoding to prepare the dataset for machine learning.
- **SQL Analysis:** Queried the data to find patterns in payload totals and launch site consistency.

### Phase 3: Interactive Visualization

- **Geospatial Analysis:** Used **Folium** to map launch sites and visualize proximity to coastlines and railways.
- **Dashboarding:** Built a **Plotly Dash** application to allow real-time filtering of success rates by payload mass and site.

### Phase 4: Machine Learning

- Developed and tuned multiple classification models: **Logistic Regression, SVM, Decision Trees, and K-Nearest Neighbors.**
- Performed hyperparameter tuning using **GridSearchCV** to maximize accuracy.

---

_Note: This project was developed as part of a deep-dive into predictive analytics and end-to-end data pipelines._
