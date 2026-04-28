# 🏥 Medical Insurance Cost Prediction

## 📌 Objective
The goal of this project is to predict medical insurance charges based on personal and lifestyle factors, and to understand the key drivers behind healthcare costs.

---

## 📊 Dataset
The dataset contains 1338 records with the following features:
- Age
- Gender
- BMI (Body Mass Index)
- Number of Children
- Smoking Status
- Region

**Target Variable:**
- `charges` → medical insurance cost

---

## 🧠 Approach

### 1. Data Exploration
- Analyzed distribution of charges
- Studied relationships between features and cost

### 2. Key Visualizations
- Smoker vs Charges
- Age vs Charges
- BMI vs Charges

### 3. Data Preprocessing
- Encoded categorical variables:
  - Gender → binary encoding
  - Smoker → binary encoding
  - Region → one-hot encoding
- Applied feature scaling using StandardScaler

### 4. Model Training
- Used **Linear Regression** to predict insurance costs

### 5. Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## 📈 Results

- **MAE ≈ 4181**
  - On average, predictions are off by ~$4000

- **RMSE ≈ 5796**
  - Indicates presence of some larger prediction errors

---

## 🔥 Key Insights

- **Smoking is the most significant factor**
  - Smokers incur dramatically higher medical costs

- **Age has a strong positive impact**
  - Older individuals tend to have higher expenses

- **BMI moderately influences charges**
  - Higher BMI is associated with increased healthcare costs

- **Children and region have minimal impact**
  - These features contribute less compared to health-related factors

- **Gender has negligible effect**
  - Insurance cost is not strongly dependent on gender

---

## 💡 Conclusion

Medical insurance costs are primarily driven by **lifestyle and health factors**, especially smoking behavior.

This suggests:
- Preventive healthcare and lifestyle improvements can reduce costs
- Insurance companies can use such models for risk assessment

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook