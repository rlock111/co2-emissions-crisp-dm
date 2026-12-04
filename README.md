# Predicting Vehicle CO2 Emissions from Basic Specifications
 
**Name:** Ryan Lock
**Student number:** T00269151
**Module:** Data Analytics
 
## Project question
 
As vehicle buyers are taxed in many countries based on CO2 emissions, this project asks: *how accurately can a vehicle's CO2 emissions be predicted from five basic specifications, and is this accurate enough to place it in the correct tax band?*
 
The intended user is a car/light vehicle buyer who wants to estimate the CO2 emissions (g/km) of a vehicle from its engine size, cylinders, transmission, fuel type and vehicle class before buying it. The project follows the six CRISP-DM phases in one notebook.
 
## Dataset
 
The data is the [Fuel consumption ratings](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64) dataset published by Natural Resources Canada, covering conventional and hybrid light-duty vehicles for model years 2015-2026 (accessed 9 November 2026). Three files are used: 2015-2024, 2025 and 2026. Each row is one vehicle model and configuration for one model year.
 
The data is released under the [Open Government Licence - Canada](https://open.canada.ca/en/open-government-licence-canada), which allows anyone to use and share it as long as the source is acknowledged. The raw CSV files are included in `data/raw/` unchanged. To download them again, use the "Fuel consumption ratings" page linked above and save the three files to `data/raw/` with the same names.
 
## Repository structure
 
- `README.md`
- `ai_log/`
  - `ai_log.md` - AI prompts, answers and my decisions
- `data/`
  - `raw/` - original Natural Resources Canada files (never changed)
    - `my2015-2024-fuel-consumption-ratings.csv`
    - `my2025-fuel-consumption-ratings.csv`
    - `my2026-fuel-consumption-ratings.csv`
    - `understanding-the-tables.xlsx` - column meanings and codes
  - `prepared/` - prepared data saved by the notebook
- `figures/` - figures saved by the notebook and used in the paper
- `notebooks/`
  - `T00269151_Lock_CA2_Notebook.ipynb` - main CRISP-DM notebook
- `paper/` - research paper draft and final PDF
- `references/`
 
The data dictionary is in the Data Description Report section of the notebook.
 
1. Clone the repository:
```
git clone https://github.com/rlock111/co2-emissions-crisp-dm.git
```
2. Install the packages:
```
pip install pandas scikit-learn matplotlib jupyter
```
3. Open `notebooks/T00269151_Lock_CA2_Notebook.ipynb` in Jupyter or VS Code. The notebook uses relative paths (`../data/raw/`, `../figures/`), so it must be run from the `notebooks/` folder.
4. Restart the kernel and run all cells. The decision tree uses a fixed random seed (`random_state=42`), so the results are the same on each run.
 
## Method and results
 
Fuel consumption columns were left out to prevent leakage, as CO2 is calculated almost directly from them. The data was split by model year: 2015-2023 for training, 2024 for validation and 2025-2026 for testing. Multiple linear regression and a tuned decision tree were compared against a baseline that predicts the average CO2 of each vehicle class.
 
| Model | Test MAE (g/km) | Test R² |
|---|---|---|
| Vehicle class mean (baseline) | 42.79 | 0.31 |
| Multiple linear regression | 25.25 | 0.74 |
| Decision tree (tuned) | 19.26 | 0.83 |
 
The decision tree had the lowest error, but its MAE was 28.03 g/km on vehicles not seen in training, and it found 76.8% of the vehicles that pay Canada's Green Levy. It is useful for comparing vehicles, but not for confirming a tax band. See the Evaluation section of the notebook for full results.
 
