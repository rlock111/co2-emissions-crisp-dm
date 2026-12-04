# Predicting Vehicle CO2 Emissions from Basic Specifications
  
## Abstract
 
As vehicle buyers are taxed in many countries based on CO2 emissions, knowing a vehicle's likely CO2 before buying can help them compare vehicles. This project predicts CO2 emissions in g/km from five basic specifications (engine size, cylinders, transmission, fuel type and vehicle class), using 11,039 light-duty vehicle configurations from Natural Resources Canada's fuel consumption ratings for model years 2015-2026. Following CRISP-DM, the fuel consumption columns were left out to prevent leakage, and the data was split by model year, with 2015-2023 for training, 2024 for validation and 2025-2026 for testing. A tuned decision tree was compared with multiple linear regression and a vehicle class baseline. On the test years, the decision tree had the lowest mean absolute error (19.26 g/km), against 25.25 g/km for regression and 42.79 g/km for the baseline. However, its error was 28.03 g/km on vehicles not seen in training, and it found only 76.8% of the vehicles that pay Canada's Green Levy. The model is useful for comparing vehicles, but not for confirming a tax band.
 
**Keywords:** CO2 emissions, light-duty vehicles, regression, decision tree, CRISP-DM, vehicle taxation
 
## 1. Introduction and Business Context
 
As vehicle buyers are taxed in many countries based on the CO2 output of the vehicle they choose, CO2 output can be a major factor in which vehicle someone decides to buy. In Ireland, cars registered from 2021 pay annual motor tax in 16 bands based on CO2, from €120 to €2,400 a year [1]. When Ireland moved car tax from engine size to CO2 in 2008, buyers changed which cars they bought, and without the change the CO2 intensity of new cars would have been about 9% higher by 2018 [2]. In Canada, the Green Levy charges $1,000 to $4,000 on new vehicles with a fuel-efficiency rating of 13 L/100 km or more [3].
 
Official CO2 ratings are published for each exact vehicle, but a buyer comparing vehicles may only know a few basic specifications. The intended user of this project is a car/light vehicle buyer who wants to estimate the CO2 emissions of a vehicle from five basic specifications (engine size, cylinders, transmission, fuel type and vehicle class) before buying it.
 
The practical objective is to help a buyer compare vehicles and judge which tax band a vehicle is likely to fall into. The analytics objective is to predict CO2 emissions in grams per kilometre from the five specifications, measured using mean absolute error (MAE). The question this project answers is: *how accurately can CO2 emissions be predicted from five basic specifications, and is this accurate enough to place a vehicle in the correct tax band?*
 
## 2. Background and Related Work
 
Several studies have predicted vehicle CO2 using the same Natural Resources Canada data. Hien and Kor used 4,973 vehicles from 2017-2021 and compared regression models with a convolutional neural network [4]. Natarajan et al. compared boosting algorithms on 7,384 vehicles and found CatBoost performed best [5], and Gurcan compared 18 regression algorithms, with ensemble methods performing best [6]. These studies show that this data can be predicted closely, but their results depend on which columns are used as inputs and how the data is split.
 
In this data, CO2 is calculated almost directly from fuel consumption, so a model that uses fuel consumption as an input is not comparable with this project. A random split would also put the same vehicle from different years in both training and test. As the intended user does not know a vehicle's fuel consumption before it is rated, this project leaves out the fuel consumption columns and splits the data by model year, to measure the error a buyer would see for a newer vehicle.
 
Official CO2 figures are also laboratory results. Dornoff et al. found that the real-world CO2 emissions of European cars were 14.1% higher than their official WLTP figures in 2022 [7]. The Canadian figures used in this project come from a different test, so the predictions cannot be treated as a buyer's real-world emissions, or as the WLTP figures used for Irish motor tax.
 
## 3. Data and Methodology
 
### 3.1 Data Source and Scope
 
This project uses Natural Resources Canada's fuel consumption ratings, which cover conventional and hybrid light-duty vehicles (cars and light trucks) from model years 2015-2026 [8]. The data is released under the Open Government Licence - Canada and was accessed on 9 November 2026. Three published files (2015-2024, 2025 and 2026) have the same 15 columns and were stacked into one table of 11,374 rows.
 
Each row is one vehicle model and configuration (engine, transmission, fuel type) for one model year, not each individual vehicle that was sold. The target is CO2 emissions in g/km, and the inputs are engine size, cylinders, transmission, fuel type and vehicle class. Battery-electric and plug-in hybrid vehicles are published separately and are out of scope.
 
### 3.2 Data Understanding and Quality
 
CO2 ranges from 94 to 608 g/km, with a mean of 253.8 g/km, and is slightly right-skewed (Figure 1). Engine size and cylinders both have a correlation of 0.82 with CO2, but also 0.92 with each other. Median CO2 differs by more than 200 g/km between vehicle classes. The findings that affected the approach most were:
 
* **Fuel consumption gives away CO2:** CO2 divided by combined fuel consumption is almost constant for each fuel type (about 23.4 for gasoline and 26.9 for diesel), so the fuel consumption and rating columns were excluded to prevent leakage.
* **Same specifications, different CO2:** the 11,374 rows only contain 973 different combinations of the five specifications. Rows with the same specifications still differ in CO2 by a median of 15 g/km, which limits how accurate any model using only these inputs can be.
* **Changes between years:** the share of manual transmissions falls from 19.1% in 2015 to 4.6% in 2026, and one make (INEOS) only appears in the test years.
* **Other issues:** E85 rows repeat gasoline vehicles, there is no column showing whether a vehicle is a hybrid, and 12 rows have CO2 values that do not match their fuel consumption.
 
![Figure 1](../figures/fig1_co2_distribution_engine.png)
 
**Figure 1.** Distribution of CO2 emissions (left) and CO2 against engine size by fuel type (right) for all 11,374 rows.
 
### 3.3 Data Preparation
 
All 334 E85 rows have a gasoline row for the same vehicle, and there is only one natural gas row, so both were removed, leaving 11,039 rows. The raw data was never changed, and each step is recorded in the preparation log in the notebook. Fuel type, vehicle class and transmission were one-hot encoded and engine size and cylinders were standardised, inside a scikit-learn pipeline [9] that only learns from the training data. Splitting the transmission code into a type and a number of gears was tested, but it gave a higher validation MAE (23.74 against 22.80 g/km), so the original code was kept.
 
### 3.4 Modelling and Evaluation Design
 
This is a regression task, carried out following the CRISP-DM phases [10]. The data was split by model year: 2015-2023 for training (8,948 rows), 2024 for validation (783 rows) and 2025-2026 for testing (1,308 rows). The baseline predicts the average CO2 of each vehicle class in the training data.
 
Two models were compared against the baseline: multiple linear regression and a decision tree. The tree's maximum depth (3 to 30) and minimum leaf size (1 to 20) were tuned on validation MAE, with a fixed random seed. The model with the lowest validation MAE was chosen and tested once on the test years. The models were evaluated with MAE, RMSE and R², with MAE also reported separately for new configurations and those already seen in training. Two practical checks were used: the Canadian Green Levy brackets [3] and the Irish motor tax bands [1].
 
## 4. Results
 
The tuned decision tree (depth 30, leaf size 1) had the lowest validation MAE and was chosen. Table 1 shows it was also the best model on the test years, with less than half the error of the baseline. Its error rose the most from validation to test.
 
**Table 1.** Model performance on the validation (2024) and test (2025-2026) years. MAE and RMSE are in g/km.
 
| Model | Validation MAE | Test MAE | Test RMSE | Test R² |
|---|---|---|---|---|
| Vehicle class mean (baseline) | 42.53 | 42.79 | 54.56 | 0.31 |
| Multiple linear regression | 22.80 | 25.25 | 33.42 | 0.74 |
| Decision tree (tuned) | 15.28 | 19.26 | 27.38 | 0.83 |
 
62.9% of test rows were configurations that also appear in the training years. The tree's MAE was 14.09 g/km on these, but 28.03 g/km on new configurations, where it only beat multiple linear regression (30.56 g/km) by 2.5 g/km. Looking up the CO2 of the same vehicle from earlier years gave an MAE of 6.64 g/km on the repeated rows.
 
**Table 2.** Practical checks for the decision tree on the test years.
 
| Check | Result |
|---|---|
| Green Levy: correct bracket (1,140 vehicles, pickups exempt) | 86.5% |
| Green Levy: vehicles that pay the levy found (224 vehicles) | 76.8% |
| Green Levy: average levy error | $177 |
| Irish bands: correct band / within one band | 72.5% / 88.5% |
| Irish bands: within one band, below band G (465 vehicles) | 68.6% |
 
![Figure 2](../figures/fig3_test_errors.png)
 
**Figure 2.** Predicted against actual CO2 (left) and errors (right) for the decision tree on the test years, by new and repeated configuration.
 
Overall the tree has little bias (-1.39 g/km), and 71.6% of its predictions are within 25 g/km, but only 55.9% of new configurations are (Figure 2). The 109 test vehicles over 350 g/km were underpredicted by 29.5 g/km on average. The largest errors were high-performance and off-road versions with the same specifications as ordinary vehicles, and INEOS, which had no training history (MAE 76.3 g/km).
 
## 5. Discussion and Evaluation
 
The technical success criterion was met, as the tree's test MAE (19.26 g/km) was less than half of the baseline's. The practical criterion was only partly met. The tree correctly shows 96.8% of vehicles that pay no Green Levy, but misses about 1 in 4 that do, mostly just over the 13 L/100 km limit. Most Irish bands below 140 g/km are only 10 g/km wide, narrower than the tree's typical error.
 
Most of the tree's advantage comes from vehicles already in the training years, where the official figure from an earlier year is more accurate than any model. For a new vehicle the realistic error is about 28 g/km, and even the average of rows with the same five specifications gives an MAE of 11.1 g/km. Higher scores in earlier work [4]-[6] cannot be compared directly without checking their inputs and split.
 
The results do not show causes. Premium gasoline vehicles have higher CO2 because they tend to be more powerful, not because of the fuel. The Irish band results are only an illustration, as the data uses Canadian test figures.
 
## 6. Recommendations and Deployment Considerations
 
The model could be given to buyers as a simple estimator that shows CO2 as a range instead of one value, and shows the official figure instead whenever the same vehicle has been sold before. It should be used to compare vehicles, not to confirm a tax band or the tax owed, and every estimate should link to the official rating. As the error increased in each year further from the training data, the model should be retrained and re-tuned when each new model year is published. Its error should be monitored by vehicle class, fuel type and new and repeated configurations, and the estimator should warn buyers when a vehicle has a make or category label not seen in training.
 
## 7. Limitations and Future Work
 
The five specifications cannot tell hybrids or high-performance versions apart from ordinary vehicles with the same specifications, which caused the largest errors. Manual vehicles were only 5.3% of the test years, so the results for them are less certain. The Canadian figures are also different from WLTP figures and from real-world emissions [7]. Future work could add a hybrid flag and drivetrain taken from model names, add weight and engine power from another source, try ensemble models such as a random forest [6], show predictions as a range, and repeat the project with European WLTP data.
 
## 8. Conclusion
 
CO2 emissions can be predicted from five basic specifications with a test MAE of 19.26 g/km using a tuned decision tree, which is clearly better than multiple linear regression and the vehicle class baseline. For a new vehicle the error is about 28 g/km, which is accurate enough to compare vehicles but not to confirm a tax band. The main recommendation is to show the official figure where one exists, and to show predictions for new vehicles as a range.
 
## Responsible AI Collaboration Statement
 
The Responsible AI Collaboration Statement is included at the end of the CRISP-DM notebook (`notebooks/T00269151_Lock_CA2_Notebook.ipynb`) in the project repository, and the prompts used are recorded in `ai_log/ai_log.md`.
 
## References
 
[1] Department of Transport, "Motor tax rates 01 January 2021," gov.ie. [Online]. Available: https://www.gov.ie/en/department-of-transport/publications/motor-tax-rates/. [Accessed: 03-Dec-2026].
 
[2] V. O'Riordan, F. Rogan, B. Ó Gallachóir, and H. Daly, "Impact of an emissions-based car tax policy on CO2 emissions and tax revenue from private cars in Ireland," *International Journal of Sustainable Transportation*, vol. 17, no. 9, pp. 969–981, 2023, doi: 10.1080/15568318.2022.2132562.
 
[3] *Excise Tax Act*, R.S.C. 1985, c. E-15, Schedule I, s. 6. [Online]. Available: https://laws-lois.justice.gc.ca/eng/acts/E-15/. [Accessed: 03-Dec-2026].
 
[4] N. L. H. Hien and A.-L. Kor, "Analysis and prediction model of fuel consumption and carbon dioxide emissions of light-duty vehicles," *Applied Sciences*, vol. 12, no. 2, Art. no. 803, 2022, doi: 10.3390/app12020803.
 
[5] Y. Natarajan, G. Wadhwa, K. R. Sri Preethaa, and A. Paul, "Forecasting carbon dioxide emissions of light-duty vehicles with different machine learning algorithms," *Electronics*, vol. 12, no. 10, Art. no. 2288, 2023, doi: 10.3390/electronics12102288.
 
[6] F. Gurcan, "Forecasting CO2 emissions of fuel vehicles for an ecological world using ensemble learning, machine learning, and deep learning models," *PeerJ Computer Science*, vol. 10, Art. no. e2234, 2024, doi: 10.7717/peerj-cs.2234.
 
[7] J. Dornoff, V. Valverde Morales, and U. Tietge, "On the way to 'real-world' CO2 values? The European passenger car market after 5 years of WLTP," International Council on Clean Transportation, Berlin, Germany, White Paper, Jan. 2024. [Online]. Available: https://theicct.org/publication/real-world-CO2-emission-values-vehicles-Europe-jan24. [Accessed: 03-Dec-2026].
 
[8] Natural Resources Canada, "Fuel consumption ratings," Open Government Portal, 2013 (last modified 30 Jan. 2026). [Online]. Available: https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64. [Accessed: 09-Nov-2026].
 
[9] F. Pedregosa et al., "Scikit-learn: Machine learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011.
 
[10] R. Wirth and J. Hipp, "CRISP-DM: Towards a standard process model for data mining," in *Proc. 4th Int. Conf. Practical Applications of Knowledge Discovery and Data Mining*, 2000, pp. 29–39.
