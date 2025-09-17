# 🚗 Used-Car Pricing Analysis (CRISP-DM)

**Goal.** Understand which factors make used cars more or less expensive, and turn those findings into inventory & pricing recommendations for a dealership.

## 🧭 Process (CRISP-DM)

1. **Business Understanding**  
   What drives price? (age, mileage, make/segment, condition/title, drivetrain, fuel, trim, region)

2. **Data Understanding**  
   Kaggle used-car subset (~426K rows). Typical columns include: `price`, `year`, `odometer`, `make`, `model`, `body/type`, `condition`, `title_status`, `fuel`, `transmission`, `drive`, `state/region`, `vin`.

3. **Data Preparation**  
   - Remove extreme prices & implausible odometer/year values  
   - De-duplicate by VIN (if present)  
   - Feature engineering: `age`, `miles_per_year`, `make_tier`, `body_group`, `condition_bucket`, `title_bucket`, `log_price`  
   - One-hot encode categoricals; standardize numerics

4. **Modeling**  
   - Baseline: **Ridge Regression** on log-price  
   - Nonlinear: **RandomForestRegressor**  
   - **5-fold CV (KFold)** on log-price RMSE; 80/20 holdout for MAE/RMSE ($)

5. **Evaluation & Insights**  
   Common patterns in large US datasets:  
   - **Age & mileage** dominate (≈ −6–10% per year; −1.5–3% per 10k mi; varies by segment)  
   - **Make/segment** premiums (Toyota/Honda/Subaru/trucks strong; some luxury depreciate faster post year 6–7)  
   - **Title/condition**: salvage/rebuilt discounts (−20% to −40%)  
   - **AWD/4WD** premiums in snow regions; **hybrid** premiums when fuel prices are high  
   - **Trim/options** add consistent but moderate lifts; geography matters

6. **Deployment (next)**  
   Weekly re-pricing using the hedonic model; inventory targeting by segment/region.

## 🛠️ How to Run

```bash
pip install -r requirements.txt
python used_car_pricing.py --csv data/used_cars.csv --out results
