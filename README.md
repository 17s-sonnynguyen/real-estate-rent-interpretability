# UAE Real Estate Rental Price Prediction: An Interpretable Machine Learning Approach

## Project Overview

This project develops a machine learning model to predict rental prices in the UAE real estate market while emphasizing **model interpretability**. Rather than focusing solely on prediction accuracy, the project aims to identify and explain the property characteristics that most influence rental prices.

A Random Forest Regressor is used to model rental prices, and permutation feature importance is applied to understand the factors driving model predictions.

---

## Objectives

The project seeks to answer the following questions:

- Which property features have the greatest impact on rental prices?
- How important are property size, location, city, and property type in determining rent?
- Can the model's predictions be explained in a meaningful and interpretable way?

---

## Dataset Description

The dataset contains rental property listings from multiple cities across the UAE.

### Target Variable

- `Rent`

### Features

| Feature | Description |
|----------|-------------|
| Address | Property address |
| Beds | Number of bedrooms |
| Baths | Number of bathrooms |
| Type | Property type |
| Area_in_sqft | Property size in square feet |
| Frequency | Rental frequency |
| Furnishing | Furnishing status |
| Purpose | Listing purpose |
| Posted_date | Date posted |
| Age_of_listing_in_days | Listing age |
| Location | Property location |
| City | City name |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

### Removed Features

To prevent target leakage, the following variables were excluded from model training:

- `Rent_per_sqft`
- `Rent_category`

---

## Methodology

### 1. Data Preparation

The following preprocessing steps were performed:

- Loaded the dataset
- Checked data types and missing values
- Removed duplicate records
- Split data into training and testing sets
- Encoded categorical variables using One-Hot Encoding
- Imputed missing numerical values using median imputation

### 2. Model Development

A **Random Forest Regressor** was selected because it provides:

- Strong predictive capability
- Robust handling of mixed data types
- Compatibility with interpretability techniques

### 3. Global Model Interpretability

Permutation Feature Importance was used to evaluate the contribution of each feature to model performance.

### 4. Individual Prediction Analysis

Selected predictions were examined to understand where the model performs well and where it struggles.

---

## Model Performance

| Metric | Value |
|----------|----------|
| Mean Absolute Error (MAE) | 25,282 AED |
| R² Score | 0.286 |

The model demonstrates moderate predictive performance. The relatively low R² score is influenced by the presence of several extreme high-value properties that are difficult to predict accurately.

---

## Key Findings

### Most Important Features

| Rank | Feature |
|--------|----------|
| 1 | Area_in_sqft |
| 2 | City |
| 3 | Type |
| 4 | Location |
| 5 | Beds |

### Interpretation

The results indicate that:

- Property size is the strongest driver of rental price.
- Geographic factors such as city and location play a major role in determining rent.
- Property type contributes substantially to rental value.
- The number of bedrooms provides additional predictive information.
- Features such as posting date and listing age contribute very little to rent prediction.

These findings align with expected real-world real estate market behavior.

---

## Example Insights

The model produced highly accurate predictions for many standard residential properties, particularly apartments and villas.

However, prediction errors increased substantially for extremely large and expensive properties such as:

- Luxury villas
- Residential buildings
- Large commercial-scale properties

These outliers significantly affect overall model performance and explain much of the prediction error observed.

---

## Project Structure

```
project/
│
├── dubai_properties.csv
├── real_estate_interpretability.ipynb
├── README.md
│
├── Part 1 - Problem Statement
├── Part 2 - Data Preparation
├── Part 3 - Model Development
├── Part 4 - Global Model Interpretability
├── Part 5 - Individual Prediction Analysis
└── Part 6 - Conclusion
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- JupyterLab

---

## Conclusion

This project demonstrates how machine learning can be used not only to predict rental prices but also to explain the factors influencing those predictions. The analysis shows that property size, city, location, and property type are the primary drivers of rental prices in the UAE real estate market.

The emphasis on interpretability provides valuable insights into market behavior and illustrates the importance of understanding model decisions alongside predictive performance.