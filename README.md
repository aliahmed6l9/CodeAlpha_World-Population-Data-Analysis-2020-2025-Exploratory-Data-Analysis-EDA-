# 🌍 World Population Data Analysis (2020-2025)

A comprehensive exploratory data analysis of 50 countries' population trends, GDP, fertility rates, and demographic indicators using Python.

## 📊 Project Overview

This project performs detailed analysis on world population data covering 50 countries across all continents. The analysis explores population trends from 2020 to 2025, economic indicators, density patterns, and demographic characteristics.

### Key Analysis Performed:
- Population trends and growth patterns (2020-2025)
- Continental population distribution
- GDP per capita vs population density relationships
- Fertility rate analysis
- Urban population percentages
- Population density by continent
- Top 10 most populated countries
- Correlation between demographic indicators

## 📁 Dataset

The dataset (`world_population_eda_dataset_50_countries.csv`) contains 50 countries with the following columns:

| Column | Description |
|--------|-------------|
| Country | Name of the country |
| Continent | Continent name |
| Area_km2 | Land area in square kilometers |
| Population_Density | Population per km² |
| Urban_Population_Percent | Percentage of urban population |
| Fertility_Rate | Average children per woman |
| Median_Age | Median age of population |
| GDP_Per_Capita_USD | GDP per capita in USD |
| Annual_Growth_Rate_Percent | Yearly growth rate percentage |
| Population_2020-2025 | Population figures for years 2020-2025 |

## 🛠️ Technologies Used

- **Python 3.0**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization

## 📈 Key Insights

The analysis reveals:
- Population distribution patterns across continents
- Economic indicators vs demographic trends
- Highest and lowest fertility rates among countries
- Urbanization trends across different regions
- Population growth trajectories from 2020-2025

## 🚀 Getting Started

## Prerequisites

### Install the required libraries:

pip install pandas numpy matplotlib
Running the Analysis
Clone the repository:

cd world-population-analysis
Launch Jupyter Notebook:

jupyter notebook
Open and run world_population_analysis.ipynb

### 📝 Analysis Steps
 Step 1: Import Libraries
 
 Step 2: Load the CSV File
 
 Step 3: Basic Data Inspection
 
 Step 4: Check Data Shape and Info
 
 Step 5: Check for Missing Values
 
 Step 6: Statistical Summary
 
 Step 7: Check Unique Values in Continent Column
 
 Step 8: Population Trend Over Years (2020–2025)
 
 Step 9: Top 10 Most Populated Countries in 2025
 
 Step 10: Bar Chart – Top 10 Populated Countries (2025)
 
 Step 11: Population by Continent (2025)
 
 Step 12: Pie Chart – Population Distribution by Continent
 
 Step 13: Top 10 Highest GDP per Capita
 
 Step 14: Scatter Plot – GDP vs Population Density
 
 Step 15: Top 10 Highest Fertility Rate
 
 Step 16: Correlation Matrix (Numeric Columns Only)
 
 Step 17: Top 10 Highest Urban Population Percentage
 
 Step 18: Growth Rate Analysis (2020–2025)
 
 Step 19: Save Cleaned Data for GitHub
 

### 📊 Sample Visualizations
 The analysis generates:
   -World population trend line (2020-2025)
   
  -Top 10 countries bar chart
  
  -Continental population distribution pie chart
  
  -GDP vs Population Density scatter plot
  
  -Population density boxplots by continent
  


### 📂 Repository Structure
text
 world-population-analysis/
 
 │
 
 ├── world_population_eda_dataset_50_countries.csv  # Raw dataset
 
 ├── world_population_analysis.ipynb                # Jupyter notebook with analysis
 
 ├── cleaned_world_population_analysis.csv          # Cleaned output data
 
 ├── README.md                                       # Project documentation
 
 └── requirements.txt                                # Python dependencies


### 🙏 Acknowledgments
  -Dataset compiled from world population statistics
  
  -Analysis inspired by global demographic trends
  
  -Built with Python's data science ecosystem
