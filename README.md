Climate Risk & Health Prediction

This repository contains my capstone project for the Digital SkillUp Africa (DSA) Data Science and Machine Learning course.

Coming from a Biology background, I wanted to approach this problem not just as a numerical exercise but also through the lens of how extreme weather conditions affect human physiology. Using mortality and weather records from Uganda (3,146 training records and 1,030 test records), I developed a machine learning pipeline to predict whether a recorded death was climate-sensitive (1) or non-climate-sensitive (0).

What’s Inside

Success Daikwo Capstone project .ipynb — My complete Jupyter Notebook, covering data cleaning, exploratory data analysis, feature engineering, model testing, hyperparameter tuning, and evaluation.

submission.csv — My final predictions for the 1,030 unseen test records.

How I Approached the Problem

1. Checking and Cleaning the Data

I started by examining all four files: Train.csv, Test.csv, data_dictionary.csv, and climate_features.csv.

There were no missing values or duplicate IDs in the main dataset. I therefore focused on cleaning whitespace in the text columns and converting deathdate into properly formatted datetime objects.

2. Exploring the Patterns (EDA)

While examining the visualisations, a few interesting patterns emerged:

Age follows a U-shaped risk pattern: Infants (age <= 1), children under five, and adults over 65 accounted for a considerably higher proportion of climate-sensitive deaths than working-age adults. This observation is consistent with biological considerations, particularly differences in thermoregulation and immune function among vulnerable age groups.

Seasonality and Geography: Mortality patterns varied noticeably across different months and between rural and peri-urban areas.

3. Feature Engineering

Rather than feeding raw columns directly into the model, I created additional features to capture potentially relevant environmental and demographic relationships.

These included:

* Diurnal Temperature Range (max_temperature - min_temperature): Created to capture daily temperature fluctuations.
* Heat-Moisture Interaction: Combined temperature and rainfall to provide a rough representation of environmental conditions associated with heat stress and vector-borne disease risks.
* Vulnerable Age Indicators: Created binary features (is_infant, is_under_5, and is_elderly) to identify potentially vulnerable age groups.
* Cyclical Month Encoding: Applied sine (sin) and cosine (cos) transformations to represent seasonal patterns.
* Geographical Feature Extraction: Extracted district names from location strings to incorporate geographical information into the models.

4. Model Testing and Tuning

I implemented all preprocessing steps, including SimpleImputer, StandardScaler, and OneHotEncoder, within a Scikit-Learn Pipeline.

I used 5-Fold Stratified Cross-Validation to evaluate model performance while maintaining a consistent preprocessing workflow and reducing the risk of data leakage.

After comparing five model configurations, Gradient Boosting emerged as the strongest performer. I subsequently optimised its parameters using RandomizedSearchCV.

Model Performance

The models were evaluated using mean ROC-AUC and F1-score across five-fold stratified cross-validation.

1. Gradient Boosting (Tuned)

* Mean ROC-AUC: 0.8213
* Mean F1-Score: 0.8100

2. Gradient Boosting (Default)

* Mean ROC-AUC: 0.8125
* Mean F1-Score: 0.8055

3. Logistic Regression

* Mean ROC-AUC: 0.8058
* Mean F1-Score: 0.8085

4. Random Forest

* Mean ROC-AUC: 0.8046
* Mean F1-Score: 0.7945

5. XGBoost

* Mean ROC-AUC: 0.7859
* Mean F1-Score: 0.7895

Best Performing Model: Tuned Gradient Boosting

The tuned Gradient Boosting model achieved the strongest overall performance, recording a mean ROC-AUC of 0.8213 and a mean F1-Score of 0.8100.

These results indicate promising classification and discrimination performance across the cross-validation folds.

The improvement over the default Gradient Boosting model also demonstrates the value of systematic hyperparameter optimisation.

Main Takeaways

1. Prioritising Early Warnings for Vulnerable Age Groups

Weather alerts and community health outreach programmes, particularly in rural communities, should prioritise households with young children and elderly residents.

2. Preparing Healthcare Facilities for Seasonal Changes

Rural health facilities can use seasonal weather patterns to anticipate healthcare demands and stock essential supplies, including oral rehydration salts, antimalarials, and respiratory care supplies ahead of peak periods.

3. Improving Water and Drainage Infrastructure in Peri-Urban Areas

Heavy rainfall can increase the risk of waterborne diseases, particularly in communities with inadequate drainage and sanitation infrastructure.

Tools Used

* Python 3
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
