# Project 2: Data Classification Using AI

**Author:** Mujeeb Arshad  
**Program:** DecodeLabs | Batch: 2026

## Overview

This project is part of the Artificial Intelligence Industrial Training Kit by DecodeLabs. It focuses on the predictive phase of AI, moving from heuristic rules to **Supervised Learning**. The goal is to build a basic classification model using a custom analytics dataset following the **IPO (Input, Process, Output)** framework.

## Dataset

- **File:** `Dataset for Data Analytics - Sheet1.csv`
- **Input Features (4 Dimensions):** `Quantity`, `UnitPrice`, `ItemsInCart`, `TotalPrice`
- **Target Variable:** `OrderStatus` (Shipped, Cancelled, Returned, Delivered, Pending)

## Tech Stack

- Python
- Pandas (Data handling)
- Scikit-Learn (Machine learning, scaling, and evaluation)

## Project Architecture

1. **Input:** Load the tabular data and extract the 4 key dimensions.
2. **Process (The Split & Scale):** \* Split the dataset into an 80% Training Set and a 20% Testing Set to remove order bias.
   - Apply `StandardScaler` to balance the dimensions so the math treats all features fairly.
3. **Model:** Train a **K-Nearest Neighbors (KNN)** classifier using the proximity principle with an optimal `K=5`.
4. **Output Validation:** Bypass the "accuracy mirage" in imbalanced data by evaluating the model's true performance using the **F1 Score**, **Precision**, **Recall**, and a **Confusion Matrix**.

## How to Run (Google Colab)

1. Open a new notebook in [Google Colab](https://colab.research.google.com/).
2. Click the **Files** folder icon on the left sidebar and upload `Dataset for Data Analytics - Sheet1.csv`.
3. Paste the project code into the cells.
4. Run the cells sequentially to load the data, train the KNN model, and output the final validation scorecard.
