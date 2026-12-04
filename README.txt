
# Module 5 - Big Data Analytics using Apache Spark

## Overview
This project demonstrates batch processing, stream processing,
and intelligent information retrieval using Apache Spark and PySpark.

The project was implemented using Google Colab.

## Technologies Used
- Python
- Apache Spark
- PySpark
- Spark Structured Streaming
- Spark MLlib
- NumPy
- Google Colab

## Programs

### Program 1: Movie Review Analysis
- Created a movie review dataset.
- Grouped reviews by sentiment.
- Counted positive and negative reviews.

### Program 2: Website Page Popularity Analysis
- Created website page visit logs.
- Counted visits for each page.
- Displayed the top 5 most visited pages.

## Case Studies

### Case Study 1: Real-Time Fraud Detection
- Used Spark Structured Streaming.
- Simulated credit card transaction streams using JSON files.
- Implemented 5-minute event-time window aggregation.
- Identified suspicious transactions based on multiple locations.

### Case Study 2: Intelligent Search Engine
- Created a directed document graph.
- Implemented PageRank with damping factor 0.85.
- Calculated TF-IDF using Spark MLlib.
- Used cosine similarity for query relevance.
- Combined PageRank and TF-IDF scores for final ranking.

## Execution Environment
- Google Colab
- PySpark
- Python 3

## How to Run
1. Download the `.ipynb` notebook.
2. Open https://colab.research.google.com/
3. Upload the notebook.
4. Execute the cells sequentially.

## Project Structure
- Module5_Spark_Programs.ipynb - Complete implementation
- README.md - Project documentation

## Note
The fraud detection case study uses simulated local JSON file
streaming rather than Kafka. The search engine uses a sample
five-document dataset for demonstration.
