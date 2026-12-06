# UAS Enterprise Analytics: Residential Appliances Energy Optimization

- **Name:** Bryan Christian Nugraha
- **NIM:** 2802419906
- **Class:** LA18

## Case Title & Summary
**Peak Load Prediction and Energy Optimization for Residential Appliances**
This project analyzes residential appliance energy use (Appliances) from energydata_complete.csv (19,735 10-minute records, Jan–May 2016) with indoor temperature, humidity, and weather sensors. It forecasts energy load and delivers actionable peak-reduction recommendations for smart home energy managers.

## Dataset Source & License
- **Source:** UCI Machine Learning Repository — Appliances Energy Prediction (`energydata_complete.csv`)
- **License:** Publicly available academic/research dataset (check UCI dataset page for exact terms).

## Key Questions
1. **Descriptive:** Which hours and days exhibit the highest average `Appliances` energy usage, and how do indoor/outdoor temperatures (`T1`–`T9`, `T_out`) and humidity (`RH_1`–`RH_9`, `RH_out`) behave across the observation period?
2. **Predictive:** How accurately can upcoming `Appliances` energy consumption be predicted using time features, indoor/outdoor sensor readings, and prior consumption lags under a time-based split?
3. **Prescriptive:** Which peak-load management rule reduces peak evening consumption most effectively, and what is the estimated Wh/kWh impact?

## Dashboard
- **Link / File:** Add public dashboard URL or `dashboard/dashboard.html`

## How to Run the Notebook
1. Open `notebook/<NIM>_analysis.ipynb` in Google Colab or Jupyter.
2. Install dependencies listed in `requirements.txt`.
3. Run all cells from top to bottom (**Restart and Run All**).

## Use of AI Tools
AI tools were used to assist with code drafting, structuring analysis steps, and drafting/editing documentation. All outputs, numbers, and code were reviewed and verified manually.
