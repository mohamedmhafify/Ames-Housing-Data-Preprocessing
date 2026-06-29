# 🏠 Ames Housing Data Preprocessing

End-to-End Data Preprocessing Pipeline on the Ames Housing Dataset (2,930 records, 82 features).

Built as part of the **NTI Creativa Data Analytics Diploma** | June 2026.

## 🔧 Key Steps
- Missing Value Imputation (Neighborhood-based grouping for Lot Frontage)
- Outlier Handling using IQR Capping
- Skewness Correction (log1p Transformation)
- Feature Engineering (Total_SF, Total_Bathrooms, House_Age)
- Multicollinearity Detection & Removal
- One-Hot Encoding
- Train/Test Split **before** Scaling (no data leakage)
- MinMax Normalization (fit on train, transform on test)

## 🛠️ Tools
Python | Pandas | NumPy | Scikit-learn | Seaborn | Matplotlib

## 👤 Author
Mohamed Mostafa Hassan Afify
- 📧 mohamedmhafify@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/mohamedmhafify)
