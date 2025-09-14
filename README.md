
# COVID-19 Data Analysis Project

## Overview

This project presents a comprehensive analysis of global COVID-19 confirmed cases and deaths data. Using publicly available datasets from the Johns Hopkins University repository, the project explores temporal trends, computes key epidemiological metrics, and visualizes the impact of the pandemic across select countries.

## Data Sources

- The confirmed cases and deaths time series data are sourced directly from the Johns Hopkins University CSSE COVID-19 GitHub repository.
- Dataset URLs:
  - Confirmed cases: [time_series_covid19_confirmed_global.csv](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv)
  - Deaths: [time_series_covid19_deaths_global.csv](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv)

## Tools and Libraries

- Python 3.x
- pandas: Data manipulation and analysis
- numpy: Numerical operations
- matplotlib & seaborn: Data visualization

## Project Workflow

### 1. Data Loading
- Import required Python libraries.
- Load the confirmed cases and deaths datasets into pandas DataFrames directly from the online repository.

### 2. Data Cleaning
- Drop unnecessary columns such as latitude, longitude, and province/state.
- Aggregate data by country by summing cases and deaths across provinces/states.

### 3. Exploratory Data Analysis (EDA)

- Display initial rows of the dataset to understand structure.
- Identify top countries by total confirmed COVID-19 cases.
- Visualize cumulative confirmed cases over time for selected countries (US, India, Brazil, Russia, France).
- Calculate and plot daily new cases to observe epidemic waves and trends.
- Compute 7-day moving averages for daily new cases to smooth fluctuations for better trend analysis.
- Create a summary table with the latest total cases, deaths, and the Case Fatality Ratio (CFR) for key countries.
- Analyze correlation between total cases and deaths globally.
- Calculate and plot daily percentage increase in confirmed cases.

## Key Metrics

- **Case Fatality Ratio (CFR)**:  
  $$
  \text{CFR} = \frac{\text{Total Deaths}}{\text{Total Cases}} \times 100
  $$
  
  This metric gives an estimate of mortality risk associated with COVID-19 in each country.

- **Correlation between total cases and deaths**:  
  Found to be 0.88, indicating a strong positive relationship between case counts and fatalities across countries.

## Visualizations

The project includes the following visualizations for analysis and presentation:

- Line charts showing confirmed cases over time for the selected countries.
- Daily new cases plotted over time to detect spreading waves.
- 7-day moving average of daily new cases to understand smoothed trends.
- Bar and summary tables showing latest statistics by country.
- Daily percentage increases aiding growth rate analysis.

You can view all generated analysis images together here:
![Alt text](https://user-gen-media-assets.s3.amazonaws.com/gemini_images/c84157ff-9b80-4f73-a652-c5d11110df19.png)


This project showcases capabilities in:

- Handling complex time series data related to global health.
- Performing data cleaning and aggregation.
- Visualizing trends and patterns using Python plotting libraries.
- Computing fundamental epidemiological statistics.
- Presenting data-driven insights useful for public health understanding and policy decision-making.

## How to Run

1. Clone this repository.
2. Install required Python libraries:
   ```
   pip install pandas numpy matplotlib seaborn
   ```
3. Run the Jupyter notebook or Python script to reproduce the analysis and visualizations.
4. Ensure internet connectivity to fetch data from the Johns Hopkins GitHub repository.

## License

This project is open-source for educational and research purposes.

***

This README provides a clear, professional, and detailed description of your COVID-19 Data Analysis project suitable for GitHub. It includes all major project steps, data sources, and key insights from your work. Let me know if you want it in a specific file format or further customized.

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/88515079/0ef7896f-2904-4801-9a5e-d96224c99596/COVID-19-Data-Analysis-Project.html)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/88515079/8c445ed2-da91-42ee-9c48-086ad489d419/owid-covid-data.csv)
