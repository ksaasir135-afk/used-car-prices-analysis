# Used Car Prices Analysis: Key Factors Influencing Resale Value

**Course:** Introduction to Information Systems  
**Section:** 904  

## Project Overview
This project analyzes a dataset of used cars to identify the primary factors influencing resale prices, including brand, manufacturing year, transmission type, and engine power. Using Python in Jupyter Notebook, the raw data was cleaned, transformed, and visualized to uncover actionable market trends.

## Repository Contents
* `used_car_analysis.ipynb`: The main Jupyter Notebook containing data cleaning, regex feature extraction, exploratory data analysis, visualizations, and interpretations.
* `train.csv`: The original raw dataset sourced from Kaggle.
* `used_cars_cleaned.csv`: The final cleaned and analysis-ready dataset exported after preprocessing.
* `README.md`: Project documentation, file structure, and team contributions.

## Tools & Technologies
* **Language:** Python
* **Libraries:** Pandas, Matplotlib, Seaborn, Regular Expressions (`re`)
* **Environment:** Jupyter Notebook

## Key Findings
* **Brand Prestige:** Luxury brands (such as Mercedes-Benz, Audi, and BMW) command significantly higher average resale prices compared to economy brands.
* **Vehicle Age & Transmission:** Newer vehicles with automatic transmissions consistently retain higher market value than older or manual vehicles.
* **Engine Power:** There is a strong positive correlation between engine horsepower (`bhp`) and resale price.

## Team Members & Task Distribution
1. **Abdulrahman Ahmed (445801836):** Formulated the research question, sourced the dataset (`train.csv`), and performed initial data exploration and understanding.
2. **Anas Abdullah Asiri (446809518):** Handled data cleaning by removing duplicate records, dropping redundant columns, and managing missing values.
3. **Ahmed Gamil (445819955):** Applied regular expressions (Regex) to extract brand names and numerical values from mileage, engine, and power columns, and created the `Car_Age` feature.
4. **Ahmed Belataris (444817279):** Conducted brand-level data aggregation and created the three visualizations along with their analytical interpretations.
5. **Osama Ali (445801952):** Exported the final analysis-ready dataset (`used_cars_cleaned.csv`), verified notebook reproducibility, and organized the GitHub repository and `README.md`.ة
