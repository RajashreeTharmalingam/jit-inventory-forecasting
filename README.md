# IT Inventory Forecasting for Automobile Service Centres

A data-driven demand forecasting system to enable Just-In-Time (JIT) inventory management for automobile service centers, reducing stockouts and holding costs using time series modeling.

## Problem Statement

Service centres face an inventory dilemma:
- Too many spare parts → high holding cost and blocked working capital  
- Too few spare parts → repair delays, vehicle downtime, and poor customer experience 

The goal is to forecast monthly demand for key spare parts so that ordering can be planned proactively instead of reactively.

## Dataset

The dataset contains historical service and billing records with the following key columns:
- `invoice_date`: Date when the spare part was billed  
- `job_card_date`: Date the service request was created  
- `business_partner_name`: Name of the service centre  
- `vehicle_no`: Vehicle registration number  
- `vehicle_model`: Model of the vehicle  
- `invoice_line_text`: Spare part / service item used during servicing 

The dataset contains 28,482 transaction records from May 2017 to January 2019 across 800+ service centers.

## Approach

The notebook `jit-inventory-spare-parts-forecast.ipynb` follows these main steps: 
- Data loading and cleaning of service centre transaction data  
- Feature engineering: date parsing, YearMonth aggregation, part-level demand creation  
- Exploratory analysis of demand patterns across parts and service centres  
- Demand pattern classification (smooth vs intermittent etc.) using zero ratios and coefficients of variation  
- Time series modelling using ARIMA for selected parts and naive / moving-average baselines  
- Model evaluation using MAE and MAPE to compare ARIMA vs naive methods 
## Tech Stack

- Python (pandas, numpy, seaborn, matplotlib)  
- statsmodels for ARIMA-based time series models  
- scikit-learn metrics for error calculation  
