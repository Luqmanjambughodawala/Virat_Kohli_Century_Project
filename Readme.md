# 📊 Performance Analysis of Virat Kohli’s 85 International Centuries

## 📌 Project Overview
This project analyzes the performance of Virat Kohli across his 85 international centuries. The goal is to extract meaningful insights from the dataset by performing data cleaning, aggregation, and exploratory data analysis using Python.

---

## 🎯 Objectives
- Analyze scoring patterns across different formats  
- Identify performance against different countries  
- Evaluate impact of captaincy on performance  
- Study match results when centuries are scored  
- Understand distribution of Player of the Match awards  

---

## 🛠️ Tech Stack
- **Python**
- **Pandas**
- **NumPy**

---

## 📂 Dataset
The dataset used in this project contains details of Virat Kohli’s 85 centuries, including:
- Runs scored  
- Strike rate  
- Opponent team  
- Match venue  
- Match result  
- Format (ODI/Test/T20)  
- Captaincy status  
- Player of the Match  

---

## 🧹 Data Cleaning
- Filled missing values:
  - `Is Captain` → replaced with `"Not Captain"`  
  - `Player of the Match` → replaced with `"Not Player of the Match"`  
- Adjusted index for better readability  

---

## 📈 Analysis Performed

### 🔹 Basic Statistics
- Highest runs scored in a century  
- Lowest runs scored in a century  
- Highest strike rate  
- Lowest strike rate  
- Total runs across all centuries  

---

### 🌍 Country-wise Analysis
- Number of centuries scored against each opponent  
- Identifies teams against which Kohli performs best  

---

### 🏟️ Venue-wise Analysis
- Frequency of centuries at different venues  
- Helps understand home vs away performance  

---

### 🧢 Captaincy Impact
- Comparison of centuries scored as:
  - Captain  
  - Non-captain  

---

### 🏆 Match Results Analysis
- Distribution of match results when Kohli scores centuries  
- Helps evaluate his contribution to team success  

---

### ⭐ Player of the Match Analysis
- Counts how often he wins Player of the Match when scoring a century  

---

### 📊 Format-wise Analysis
- Number of centuries in:
  - Test  
  - ODI  
  - T20  
- Match results across formats when centuries are scored  

---

## 🔍 Key Insights (Sample – Expand Further)
- Kohli shows dominance against specific teams.  
- A large portion of his centuries contributes to match wins.  
- Performance consistency varies across formats.  
- Captaincy may influence scoring patterns.  

---

## 🚀 Future Improvements
- Add data visualization (Matplotlib / Seaborn)  
- Perform time-based analysis (year-wise trends)  
- Analyze strike rate vs match result correlation  
- Include advanced metrics like consistency index  

---

## ▶️ How to Run

### 1. Install Dependencies
```bash
pip install pandas numpy