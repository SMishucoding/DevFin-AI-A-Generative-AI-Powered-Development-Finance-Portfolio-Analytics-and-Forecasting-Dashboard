# DevFin-AI-A-Generative-AI-Powered-Development-Finance-Portfolio-Analytics-and-Forecasting-Dashboard
# DevFin AI

### A Generative AI-Powered Development Finance Portfolio Analytics and Forecasting Dashboard

**Author:** Siddika Bhuiyan Mishu  
**Course:** DATA 624 – Data Science in Finance  
**University:** University of Maryland, Baltimore County (UMBC)  
**Project Track:** Track B – Product/Application

## Project Overview

DevFin AI is an interactive financial analytics application designed to support development finance professionals in analyzing project portfolios, financing trends, geographic concentration, and investment patterns.

The application integrates 211 development projects across Energy, Agriculture, and Water, covering 95 geographic labels. It combines traditional financial analytics, machine learning, forecasting, and generative AI within a single Streamlit dashboard.

## Key Features

- **Portfolio Overview:** Interactive project database and sector-level analysis.
- **Financial Analytics:** Financing allocation and investment analysis.
- **Concentration Analysis:** Geographic financing concentration using the Herfindahl-Hirschman Index (HHI).
- **Forecasting:** Comparison of five forecasting models and illustrative financing scenarios.
- **Project Clustering:** K-means segmentation of agricultural projects by financing size.
- **AI Assistant:** Portfolio intelligence and document-based question answering using Retrieval-Augmented Generation (RAG).

## Technologies Used

Python, Pandas, NumPy, Scikit-learn, Statsmodels, Plotly, Streamlit, PyTorch, Hugging Face Transformers, Qwen2.5-0.5B-Instruct, TF-IDF, and cosine similarity.

## Installation and Usage

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install the required dependencies:

   `pip install -r requirements.txt`

4. Launch the application:

   `python -m streamlit run app.py`

5. Open the local URL displayed in the terminal.

The AI model may require an internet connection during its initial download. No paid API key is required.

## Key Results

- Integrated 211 unique development projects across three sectors.
- Identified Energy as the sector with the highest geographic financing concentration (HHI: 884.65).
- Identified the historical mean as the best-performing forecasting model in the backtest (MAE: USD 108.17 million).
- Identified two agricultural financing-size clusters with a silhouette score of 0.5604.
- Implemented a RAG pipeline using 199 text chunks extracted from three project documents.

## Limitations

The forecasting analysis is based on limited historical observations. Financing definitions differ across sectors, and clustering represents financing size rather than credit risk. AI-generated responses require verification against source documents. End-to-end local RAG testing remains incomplete.

## Disclaimer

This application was developed for academic purposes as part of DATA 624. It does not represent an official World Bank analytical product or financial recommendation.
