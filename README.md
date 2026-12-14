Climate Risk and Health Predictions — DSA Capstone Project Group 175

About the Project

Welcome to my Data Science and Machine Learning capstone project! As a biology graduate transitioning into data science, my goal with this project is to explore how environmental and demographic factors are linked to health outcomes in Uganda, and to build an end-to-end machine learning pipeline that predicts climate-sensitive mortality risk.

Project Overview

Using demographic, geographic, and local weather records from Uganda (October 2007 to December 2022), this project predicts whether a recorded death is climate-sensitive (1) or not (0). Beyond building a predictive model, I focused on translating the data patterns into practical, epidemiological insights.

The Data

•	Train (1).csv: Contains 3,146 records and 13 columns, with no missing values or duplicate IDs. Of these records, 2,047 (65.1%) are climate-sensitive (1) and 1,099 (34.9%) are non-climate-sensitive (0).

•	Features: ID, zone, gender, deathdate, age, avg_temperature, max_temperature, min_temperature, precipitation, latitude, longitude, location, and the target variable is_climate_sensitive.

•	Test.csv: Contains 1,030 unlabeled records across 12 columns, held out completely from training and used to generate the final submission predictions.

What’s in the Repository
File	What it covers

Success Daikwo Capstone.ipynb	Complete end-to-end workflow: data inspection, cleaning, EDA visualizations, feature engineering, model comparison, hyperparameter tuning, and feature importance.

climate_risk_submission.csv	

Final test set predictions generated for the 1,030 records in Test.csv.

How to Run It

1.	Clone this repository and ensure Python 3.10+ is installed along with pandas, numpy, matplotlib, seaborn, and scikit-learn:
   
pip install pandas numpy matplotlib seaborn scikit-learn jupyterlab
Use code with caution.
2. Place the dataset files (Train (1).csv and Test.csv) in the root directory.
3. Launch JupyterLab and run Success Daikwo Capstone.ipynb from top to bottom:

jupyter lab

Use code with caution.
Methodology & Modeling Approach
•	Exploratory Data Analysis: Examined target class balance, age density curves, rural vs. peri-urban mortality rates by gender, monthly seasonal trends, and Pearson correlations.

•	Feature Engineering: Created domain-specific variables including biological vulnerability flags (is_infant_under5, is_elderly_65plus), diurnal temperature range (max_temperature - min_temperature), rainfall-temperature interaction terms, heavy rainfall flags, and cyclical month encodings (sin/cos) to capture Uganda's rainy seasons.

•	Pipeline & Validation: Built a leak-free scikit-learn ColumnTransformer pipeline (SimpleImputer + StandardScaler + OneHotEncoder) and evaluated Logistic Regression, Random Forest, and Gradient Boosting using 5-fold Stratified Cross-Validation, followed by hyperparameter tuning via RandomizedSearchCV.

Key Findings

•	Age is by far the strongest predictor: age shows a strong negative Pearson correlation (~ -0.44) with climate-sensitive mortality. Looking at the age distribution, climate-sensitive deaths spike sharply among infants and young children (ages 0–5), whereas non-climate-sensitive deaths are concentrated in older adult populations. Biologically, this reflects the high vulnerability of under-5 children to vector-borne and waterborne diseases (such as malaria and diarrheal illnesses).

•	Seasonal & weather patterns: Climate-sensitive mortality fluctuates across the year—peaking around January (~69%) and November (~69%), and dipping in March (~60%) and September–October (~61%). Single-day raw temperature and precipitation show weak standalone linear correlations with the target, making engineered interaction and seasonal features necessary to capture weather effects.

•	Zone & Gender: Both Rural and Peri-urban zones exhibit high proportions of climate-sensitive cases (~63–68%), with slightly higher proportions observed among female records across both zones.

Limitations

•	Dominance of the age baseline: Because age alone separates a large proportion of climate-sensitive cases, single-day weather readings provide only incremental predictive lift over demographic features. Incorporating multi-week lagged rainfall, humidity, and vegetation indices (NDVI) would better capture disease incubation timelines.

•	Associations, not causation: The models capture statistical patterns in historical mortality records and should be used for public health planning and awareness rather than clinical diagnosis.
 
Author: Success Daikwo Group 175
Track: Data Science & Machine Learning (Digital SkillUp Africa)
