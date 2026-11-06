# Data Analytics CA2 Project Proposal

**Name:** Ryan Lock
**Student number:** T00269151
**Title:** Predicting vehicle CO2 emissions from basic specifications

Proposal is written based on approval check criteria

## 1\. Problem and intended user

As vehicle buyers are taxed in many countries based on the CO2 output of the chosen vehicle and due to personal preference, CO2 output is a major factor in which vehicle someone decides to buy.

The intended user of this project is a car/vehicle buyer who wants to estimate the CO2 emissions of a vehicle from its basic specifications before buying it.

## 2\. Dataset and source

This project will use a [dataset published by Natural Resources Canada](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64) which covers conventional and hybrid "light-duty vehicles" (cars and light trucks) from model years 2015-2026, combined from three published files (2015-2024, 2025 and 2026). Battery-electric and plug-in hybrid vehicles are published separately and are out of scope.

This dataset is released under the [Open Government Licence - Canada](https://open.canada.ca/en/open-government-licence-canada), which allows for anyone to use the dataset as long as the source is acknowledged and linked to where possible.

## 3\. Unit of analysis

Each row in the dataset is one vehicle model and configuration (engine, transmission, fuel type) for one model year, not for each individual vehicle that was sold.

## 4\. Proposed method

This project will use multiple linear regression based on technical factors (engine size, cylinders, transmission, fuel type, vehicle class) to predict CO2 emissions in grams per kilometre.
This project will compare the multiple linear regression against a baseline which predicts the average CO2 emissions for each vehicle size class.

## 5\. Success criteria

The project will be considered successful if the model has a lower mean absolute error than the baseline on the held-out 2025-2026 model years, and if the error is small enough to place a vehicle in the correct tax band (or the one next to it).

## 6\. Risks and limitations

* As CO2 emissions are calculated almost directly from fuel consumption, the fuel consumption columns (city, highway, combined, mpg) will not be used as inputs. The CO2 rating and smog rating columns will also be excluded to prevent leakage.
* As the same configuration can appear across multiple model years, the data will be split by model year: 2015-2023 for training, 2024 for validation and 2025-2026 for testing. Because many test-year configurations also appear in earlier years, error will be reported separately for new and repeated configurations.
* These datasets use [Canadian test figures](https://natural-resources.canada.ca/energy-efficiency/transportation-energy-efficiency/fuel-consumption-testing), which are different from the test figures used for tax in other countries, so this is a limitation of the project.
* Another limitation is that in these datasets, there is a large majority of vehicles with automatic transmission than a manual transmission. This can affect usability of results in other countries where manual transmission is more common.

