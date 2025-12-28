# House Price Prediction (Nepali Housing Dataset)

## Project Overview
This project predicts house prices in Nepal using a beginner-friendly machine learning workflow.  
The goal is to demonstrate the complete ML pipeline in a simple and understandable way.

## Dataset
The dataset used is the **Nepali Housing Dataset**, which contains:

- `Title` – Title of the listing  
- `Address` – Property address  
- `City` – City/district of the property  
- `Price` – Price in Nepalese Rupees  
- `Bedroom` – Number of bedrooms  
- `Bathroom` – Number of bathrooms  
- `Floors` – Number of floors  
- `Parking` – Number of parking spaces  
- `Face` – Direction property is facing  
- `Year` – Year of construction  
- `Views` – Number of views  
- `Area` – Area of the property (Anna, Ropani, Kattha, Sq. feet)  
- `Road` – Road description  
- `Road Width` – Width of the road  
- `Road Type` – Road type (Blacktop, Graveled, etc.)  
- `Build Area` – Area occupied by the house  
- `Posted` – Date posted  
- `Amenities` – Amenities like Garden, Security, etc.

---

## Project Workflow

1. **Data Loading & Exploration**  
   - Load dataset using pandas  
   - View first few records to understand the structure  

2. **Data Cleaning & Preprocessing**  
   - Selected beginner-friendly columns: `City`, `Bedroom`, `Bathroom`, `Floors`, `Parking`, `Area`, `Road Width`, `Amenities`, `Price`  
   - Filled missing numeric values with 0 or median  
   - Converted `Area` to square feet  
   - Counted number of amenities to create `Amenity_Count`  
   - Encoded `City` as numeric using LabelEncoder  

3. **Feature Selection**  
   - Features: `City`, `Bedroom`, `Bathroom`, `Floors`, `Parking`, `Area_sqft`, `Road Width`, `Amenity_Count`  
   - Target: `Price`  

4. **Model Training**  
   - Used **Linear Regression** (simple and beginner-friendly)  
   - Split dataset into 80% training and 20% testing  

5. **Evaluation**  
   - Metrics: **R² Score** and **Root Mean Squared Error (RMSE)**  
   - R² Score indicates how well the features explain price variance  
   - RMSE shows average prediction error  

6. **Visualization**  
   - Scatter plot of Actual vs Predicted prices to check model performance  

---

## How to Run the Project

1. Open **Jupyter Notebook** in the project folder.  
2. Make sure `nepali_housing.csv` is in the same folder as the notebook.  
3. Run all cells **in order**.  
4. Check outputs:  
   - First few rows of the dataset  
   - Cleaned numeric features  
   - Predicted prices and evaluation metrics  
   - Actual vs Predicted scatter plot  

---

## Conclusion

- This beginner-friendly project demonstrates the complete ML workflow.  
- Shows how to clean data, preprocess, encode categorical features, train a simple model, evaluate, and visualize results.  
- Can be extended with more advanced preprocessing or additional features for better accuracy.

---

## Tools & Libraries Used

- Python 3.x  
- Jupyter Notebook  
- pandas, numpy, matplotlib  
- scikit-learn (LinearRegression, LabelEncoder, train_test_split)
