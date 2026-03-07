# 📊 Customer Segmentation & Strategic Expansion – Sticks Kebob Shop
A complete marketing analytics project applying **K‑Means clustering**, **segment profiling**, and **location analysis** to recommend the best expansion strategy for Sticks Kebob Shop.
<img width="839" height="476" alt="Screenshot 2026-03-07 175428" src="https://github.com/user-attachments/assets/96dfc791-c241-41b4-8e2f-f5b8d1092460" />
<img width="1010" height="641" alt="Screenshot 2026-03-07 175414" src="https://github.com/user-attachments/assets/35878b77-8a8e-4c54-9095-209dbc14144f" />
<img width="820" height="523" alt="Screenshot 2026-03-07 175442" src="https://github.com/user-attachments/assets/8bb77712-593e-4d04-81e8-05fb3e03f3e3" />

---


## 📚 Table of Contents

1. [Overview](#overview)  
2. [Business Problem](#business-problem)  
3. [Dataset](#dataset)  
4. [Tools & Technologies](#tools--technologies)  
5. [Project Structure](#project-structure)  
6. [Dashboard & Analysis Features](#dashboard--analysis-features)  
7. [How to Run](#how-to-run)  
8. [Final Recommendations](#final-recommendations)  
9. [Author](#author)

---

## 🧩 Overview

This project analyzes customer behavior and demographic patterns to identify the most attractive customer segment and the best location for Sticks Kebob Shop’s next restaurant.

> “Five distinct customer clusters were identified; however, the Healthy Convenience Fans segment was selected as a primary target.”  

The analysis combines **K‑Means clustering**, **descriptive profiling**, and **location scoring** to deliver a data‑driven expansion strategy.

---

## 🏷️ Business Problem

Sticks Kebob Shop has customer profile data but lacks clarity on:

- Which customer segment offers the highest strategic value  
- Which of the four potential locations (A, B, C, D) best aligns with the target segment  
- How to position and market the brand in the new area  

> “Sticks Kebob Shop is struggling to decide the best location for its expansion… based on alignment with its most attractive customer segment.”  

This project solves that decision-making challenge.

---

## 📊 Dataset

Two datasets were used:

### **1. Bases Dataset (M‑0866X‑Bases.csv)**  
Used for behavioral segmentation  
- Variables B1–B4  
- Standardized before clustering  
- “Don’t Know” responses treated as missing  
- Median imputation applied  

### **2. Descriptors Dataset (M‑0866X‑Descriptors.csv)**  
Used for demographic profiling  
- Not imputed  
- Merged using respondent ID  

### **Data Preparation Highlights**
- Only existing customers (Cust = 1) included  
- K‑Means clustering applied  
- Elbow Method + Silhouette Score used to determine optimal k  
- k = 5 selected (Silhouette = 0.277)

> “The five clusters provided the most insightful, actionable, and distinct segments.”  

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---------|-------|
| Data Cleaning | Python (Pandas, NumPy) |
| Modeling | K‑Means Clustering, Logistic Regression |
| Visualization | Matplotlib, Seaborn |
| Documentation | PDF Report |
| Version Control | Git & GitHub |

---

## 📁 Project Structure

```
📦 sticks-kebob-customer-segmentation
│
├── 📄 Marketing Analytics - Final Report.pdf
├── 📄 README.md
├── 📂 data/
│   ├── M-0866X-Bases.csv
│   └── M-0866X-Descriptors.csv
├── 📂 notebooks/
│   └── segmentation_analysis.ipynb
└── 📂 visuals/
    ├── elbow_method.png
    ├── silhouette_scores.png
    ├── pca_clusters.png
    └── feature_importance.png
```

---

## 📈 Dashboard & Analysis Features

### **1. K‑Means Clustering**
- 5 customer segments identified  
- Cluster 0 (“Healthy Convenience Fans”) selected as primary target  
- Validated using logistic regression (ROC‑AUC = 0.96)

### **2. Segment Profiles**
| Segment | Size | Key Traits |
|--------|------|------------|
| Healthy Convenience Fans | 29.1% | Health‑minded, quality‑focused |
| Everyday Balanced Diners | 27.1% | Mainstream, easy‑to‑please |
| Local Loyalists | 19.7% | Community‑oriented, loyal |
| Taste & Ambiance Seekers | 13.8% | Experience‑driven |
| Price‑Sensitive Pragmatists | 10.3% | Value‑focused |

> “Health-minded, careful decision-makers who value quality and consistency.”  


---

### **3. Location Analysis**
Four locations (A–D) compared using:

- Population  
- Median income  
- Total consumer spend  
- Lifestyle alignment  

**Location D** ranked highest.

> “Location D is recommended… due to its high population density, strong customer spending, and alignment with health‑focused, digitally engaged consumers.”  


---

### **4. Positioning & Marketing Strategy**
- **Positioning:** “Fuel your day with fresh, healthy Mediterranean food.”  
- **Product:** Fresh, health‑focused Mediterranean menu  
- **Price:** Mid‑tier value pricing  
- **Place:** High‑traffic zones in Location D  
- **Promotion:** Digital-first (Instagram, TikTok, app orders)

---

## ▶️ How to Run

1. **Clone the repository**
   ```
   git clone https://github.com/yourusername/sticks-kebob-segmentation.git
   ```

2. **Install dependencies**
   ```
   pip install -r requirements.txt
   ```

3. **Open the Jupyter Notebook**
   ```
   jupyter notebook notebooks/segmentation_analysis.ipynb
   ```

4. **Run all cells** to reproduce:
   - Data preparation  
   - Clustering  
   - Profiling  
   - Location scoring  

5. **Review the final PDF report** for insights and recommendations.

---

## 🧭 Final Recommendations

### **1. Target Segment: Healthy Convenience Fans**
- Largest segment (29.1%)  
- Strong alignment with brand values  
- High profitability potential  

### **2. Expansion Location: Location D**
- Highest population (57,509)  
- Strong consumer spending ($1.184B)  
- Young, health‑oriented demographic  

### **3. Marketing Strategy**
- Digital-first campaigns (Instagram, TikTok)  
- Partnerships with gyms, offices, wellness groups  
- Loyalty + order‑ahead programs  

### **4. Positioning**
**“Fresh, healthy Mediterranean food for busy, health‑conscious lifestyles.”**

---

## 👤 Author

- Sandra Raj P Data Analyst
- 📧 Email: sandraraj36@gmail.com
- 💼 LinkedIn: www.linkedin.com/in/sandrarajp
- 📂 Portfolio:[https://sandra-zvtm.vercel.app/]


Just tell me what you’d like to add next.
