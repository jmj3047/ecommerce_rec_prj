# E-Commerce Recommendation System (GCP BigQuery + Vertex AI · YouTube DNN)

> 🇰🇷 The original repository snapshot (with Korean notebook notes) is preserved on the [`korean`](https://github.com/jmj3047/ecommerce_rec_prj/tree/korean) branch.

## Overview

End-to-end e-commerce product recommendation pipeline built on **Google Cloud Platform (BigQuery + Vertex AI)**, adapting the two-stage **YouTube Deep Neural Network (DNN)** recommendation architecture (candidate generation & ranking) with scalable SQL feature engineering.

## Key Files

| Path | Description |
| --- | --- |
| [`ecommerce_v04_origin.ipynb`](ecommerce_v04_origin.ipynb) | End-to-end BigQuery data extraction, EDA, feature engineering, and DNN candidate generation notebook |
| `candidate_generation.h5` / `candidate_generation_v2.h5` | Saved Keras candidate-generation model weights |

## Architecture & Workflow

1. **Data Ingestion & Feature Engineering (BigQuery):** Queried transactional order, product, aisle, and department tables directly from BigQuery into Vertex AI Workbench.
2. **Exploratory Data Analysis & Sampling:** Analyzed order day-of-week, hour-of-day, and repeat-purchase distributions across sampled user cohorts.
3. **Candidate Generation Modeling:** Implemented a deep neural network inspired by the YouTube DNN recommendation architecture using TensorFlow/Keras.

## Tech Stack

`Python` `GCP BigQuery` `Vertex AI` `TensorFlow / Keras` `YouTube DNN` `Pandas`

## Walkthrough

- Detailed technical write-up: [E-Commerce Recommendation System Blog Post](https://jmj3047.github.io/2023/04/03/Ecommerce_Rec/)
