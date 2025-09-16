# CORD-19 Data Explorer

This project analyzes the CORD-19 research dataset (metadata.csv) and provides
a simple Streamlit application for interactive exploration.

## Features
- Load and clean metadata from COVID-19 research papers
- Explore publications by year and journal
- Generate word cloud of paper titles
- Interactive web app using Streamlit

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Frameworks_Assignment.git
   cd Frameworks_Assignment
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run Streamlit app:
   ```bash
   cd app
   streamlit run app.py
   ```

## Dataset
Download `metadata.csv` from [CORD-19 Kaggle Dataset](https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge)  
and place it inside the `data/` folder.
