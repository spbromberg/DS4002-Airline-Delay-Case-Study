# Forecasting Airline Delays at Washington Dulles International Airport

This repository contains a DS 4002 case study based on Project 2 by Angelika Baloy, Samuel Bromberg, and Inmar Chavarria.

## Case Study Question

How well can historical departure data help forecast daily flight delays at Washington Dulles International Airport (IAD)?

The case study focuses on United, American, and Delta flights. Its primary outcomes are the daily percentage of flights delayed by 15 minutes and average departure delay in minutes. Students explore the data, build forecasts, compare them with later observations, and explain what the results can tell a traveler.

## Data

The flight records come from the U.S. Department of Transportation’s [Bureau of Transportation Statistics (BTS) Detailed Statistics Departures database](https://www.transtats.bts.gov/ontime/Departures.aspx). The data covers IAD departures by United, American, and Delta during 2024 and 2025.

The repository includes six airline-by-year raw CSV files and two combined files:

- `Data/Raw Data/` contains the raw files.
- `Data/Combined Data/IAD_2024_Combined.csv` and `Data/Combined Data/IAD_2025_Combined.csv` contain the combined files used for analysis.

A flight counts as delayed when its departure delay is 15 minutes or more. The daily delay rate is the number of delayed flights divided by the number of flights with usable delay data that day. See [Data/README.md](Data/README.md) for the data dictionary, provenance, preparation notes, and limitations.

## Repository Contents

```text
Data/
  Raw Data/
  Combined Data/
  README.md
  explanatory_plots.jpeg
Scripts/
  01_Airline_Project_EDA&Cleaning.ipynb
  02_Airline_Project_Analysis_revised.ipynb
Supplemental Materials/
  References.md
Hook.pdf
Rubric.pdf
LICENSE
README.md
```

## Analysis Workflow

1. Run the EDA and cleaning notebook to inspect the data and prepare the analysis files.
2. Run the forecasting notebook to create daily delay measures and examine time-series patterns.
3. Use 2024 as the historical training period and 2025 as the holdout period.
4. Compare a simple baseline with ARIMA and SARIMA forecasts.
5. Evaluate forecast errors and explain the results and limitations in a concise report.

The case study evaluates forecasts using mean absolute error (MAE) and root mean squared error (RMSE). For delay rate, report errors in percentage points. Forecast accuracy describes performance over this historical test period; it does not guarantee whether an individual flight will be delayed.

## Running the Notebooks

The notebooks are designed for Google Colab. Open each notebook from the `Scripts/` folder and follow the instructions in the notebook. Confirm that data paths match the locations documented above. Record the Python and package versions used if they differ from the original project environment.

## Software and Platform

The original project used Google Colab and Python. Its README reports pandas 2.2.3, matplotlib 3.10.0, seaborn 0.13.2, and statsmodels 0.15.0. These versions may differ from your current runtime.

## Supplemental Materials

See [Supplemental Materials/References.md](Supplemental%20Materials/References.md) for the BTS explainer and forecasting resources. Two sources from that folder should also be printed for the hard-copy submission.

## Source Project and Attribution

This case study adapts work from [DS4002 Project 2, Group 5](https://github.com/AngelikaBaloy/DS4002-Project2-Group5). The original project used BTS airline departure data. See the repository’s `LICENSE` file for code reuse terms, and retain attribution to the project group and BTS.

## License

The source project’s license is included in this repository. Refer to `LICENSE` for its terms.
