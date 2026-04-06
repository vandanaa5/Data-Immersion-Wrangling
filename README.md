Netflix Data Wrangling Project

Project Overview
This project focuses on cleaning and transforming the Netflix Movies and TV Shows dataset into an analysis-ready format. The dataset contains information about various titles including movies and TV shows available on Netflix.

---

Dataset Information
- **Dataset Name:** Netflix Movies and TV Shows  
- **Source:** Kaggle  
- **Total Records:** 8807  
- **Total Features:** 12  

---

Objectives
- Identify data quality issues  
- Clean and preprocess the dataset  
- Perform feature engineering  
- Prepare dataset for analysis  

---

Data Cleaning Steps

The following cleaning operations were performed:

- Filled missing values:
  - `director` → "Unknown"  
  - `cast` → "Not Available"  
  - `country` → "Unknown"  
  - `rating` → "Not Rated"  

- Removed rows with missing `date_added`  

- Converted `date_added` to datetime format  

- Removed duplicate records  

- Cleaned `duration` column:
  - Extracted numeric values into `duration_int`  
  - Created `duration_type` (Minutes / Season)  

---
Feature Engineering

New features created:

- `year_added` → Year content was added  
- `month_added` → Month content was added  
- `content_age` → Difference between current year and release year  
- `duration_int` → Numeric duration value  
- `duration_type` → Type of duration (Minutes / Season)  

---

Key Insights

- Movies are more frequent than TV Shows on Netflix  
- Significant increase in content addition after 2016  
- United States produces the highest number of titles  
- Wide variety of genres and global content distribution  

---

Project Structure


---

Tools & Technologies Used

- Python  
- Pandas  
- VS Code  

---

Conclusion

The dataset was successfully cleaned and transformed into a structured format suitable for further analysis and visualization. This project demonstrates essential data wrangling skills including handling missing values, correcting inconsistencies, and feature engineering.

---

Author
- Chokkaraju Vandana
