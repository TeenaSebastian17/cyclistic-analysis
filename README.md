# Cyclistic Bike-Share Analysis 🚴‍♀️

## 📌 Project Overview
This project analyzes user behavior patterns in Cyclistic, a bike-sharing company, to identify key differences between casual riders and annual members. The goal is to uncover insights that can help convert casual riders into long-term members.

---

## 🎯 Business Objective
Analyze user behavior to:
- Identify trends in ride usage  
- Compare casual riders vs members  
- Provide recommendations to convert casual riders into members  

---

## 📂 Dataset
- **Source:** Divvy Trips 2020 Q1 (Public Dataset)  
- The dataset contains ride details such as:
  - ride_id  
  - rideable_type  
  - started_at, ended_at  
  - station details  
  - user type (member / casual)  

---

## 🛠️ Tools & Technologies
- Python  
- Pandas  
- Matplotlib  
- Google Colab  
- GitHub  

---

## 🔄 Data Cleaning & Preparation
- Converted `started_at` and `ended_at` from object to datetime format  
- Created a new column `ride_length` using:
```
ride_length = ended_at - started_at
```
- Removed outliers by restricting ride duration between 0 and 24 hours  
- Created a new column `day_of_week` for weekday vs weekend analysis  
- No major missing value handling was required  

---

## 📊 Analysis & Visualizations

### 1. Average Ride Length by User Type
![Chart 1](outputs/chart1.png)

Casual riders have significantly longer ride durations compared to members, indicating leisure usage versus commute usage.

---

### 2. Number of Rides by User Type
![Chart 2](outputs/chart2.png)

Members account for a significantly higher number of rides, showing more frequent usage patterns.

---

### 3. Rides by Day of Week
![Chart 3](outputs/chart3.png)

Members have higher ride counts during weekdays, while casual riders are more active during weekends, reflecting commuting versus leisure usage.

---

### 4. Average Ride Length by Day of Week
![Chart 4](outputs/chart4.png)

Ride durations are longer on weekends, especially for casual riders, while members maintain shorter and more consistent ride durations throughout the week.

---

## 🧠 Key Insights
- Casual riders prefer long, leisure rides, mainly on weekends  
- Members prefer short, frequent rides, mainly on weekdays  
- There is a clear behavioral difference between the two user groups  

---

## 💡 Recommendations
- Offer trial memberships or first-time discounts  
- Introduce weekend-only passes for casual riders  
- Provide exclusive weekend perks for members  
- Offer discounts for longer rides to attract casual users  

---

## 📁 Project Structure
```
cyclistic-analysis/
│
├── README.md
├── data/
│   └── raw/
│       └── Divvy_Trips_2020_Q1.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── outputs/
│   ├── chart1.png
│   ├── chart2.png
│   ├── chart3.png
│   └── chart4.png
```

## 🚀 How to Run the Project
1. Clone the repository  
2. Open the notebook in Google Colab or Jupyter Notebook  
3. Install required libraries:
```
pip install pandas matplotlib
```
4. Run all cells  

---

## 👩‍💻 Author
Teena Sebastian
