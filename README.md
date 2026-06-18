# MRTB2173 Activity 5.3 - Streamlit Search and Filter Dashboard

This project builds an interactive Streamlit dashboard with search and filtering features.

## Objective

The objective of this activity is to build a Streamlit dashboard that allows users to filter and search sales data interactively.

## Project Structure

MRTB2173-51-Activity-5.3/
|-- data/
|   |-- sales.csv
|-- dashboard/
|   |-- dashboard_filter.py
|-- requirements.txt
|-- .gitignore
|-- README.md

## Dashboard Features

- View sales dataset interactively
- Filter by region
- Filter by product
- Filter by units sold range
- Search product name
- Visualize revenue over time

## Dataset Columns

The dashboard expects the sales.csv file to contain:

- date
- region
- product
- units_sold
- revenue

## How to Run Locally

Install requirements:

pip install -r requirements.txt

Run the Streamlit dashboard:

streamlit run dashboard/dashboard_filter.py

## Streamlit Cloud Deployment

Use the following main file path:

dashboard/dashboard_filter.py

## Reflection

This activity demonstrates how Agile Data Science teams improve a dashboard by adding interactive search and filtering capabilities.

The dashboard allows users to explore sales records more efficiently and identify patterns by region, product and units sold.