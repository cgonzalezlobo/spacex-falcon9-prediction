# SpaceX Falcon 9 First Stage Landing Prediction
### IBM Data Science Professional Certificate — Applied Data Science Capstone

## Overview
This project predicts whether the Falcon 9 first stage will successfully land after launch. SpaceX advertises Falcon 9 launches at $62M vs competitors at $165M+, with much of the savings coming from first stage reusability. Predicting landing success allows us to estimate launch costs and provides insight into SpaceX's competitive advantage.

## Project Structure
````
├── Module 1/
│   ├── 01_jupyter-labs-spacex-data-collection-api-v2.ipynb
│   ├── 02_jupyter-labs-webscraping.ipynb
│   └── 03_labs-jupyter-spacex-Data wrangling-v2.ipynb
├── Module 2/
│   ├── 01_jupyter-labs-eda-sql-coursera_sqllite.ipynb
│   ├── 02_jupyter-labs-eda-dataviz-v2.ipynb
│   └── 03_lab-jupyter-launch-site-location-v2.ipynb
├── Module 3/
│   └── (Plotly Dash dashboard screenshots)
├── Module 4/
│   └── SpaceX-Machine-Learning-Prediction-Part-5-v1.ipynb
└── Module 5/
    ├── ds-capstone-template-coursera.pptx
    └── ds-capstone-template-coursera.pdf
````
## Methodology
- **Data Collection** — SpaceX REST API v4 and Wikipedia web scraping
- **Data Wrangling** — Missing value imputation, one-hot encoding, binary Class label creation
- **EDA** — SQL queries and data visualizations (Matplotlib/Seaborn)
- **Interactive Analytics** — Folium maps and Plotly Dash dashboard
- **Machine Learning** — Logistic Regression, SVM, Decision Tree and KNN with GridSearchCV (10-fold CV)

## Key Findings
- KSC LC-39A is the most successful launch site (41.7% of all successful launches)
- Launch success rate grew from 0% in 2010–2012 to over 90% by 2019
- ES-L1, GEO, HEO and SSO orbits achieved 100% success rate
- Decision Tree was the best model with 88.93% validation accuracy
