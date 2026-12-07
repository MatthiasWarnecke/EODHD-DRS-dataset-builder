# EODHD-DRS-dataset-builder
The long name of this project is "Building a Dataset for Dynamic-Stock-Recommendation based on EODHD API". The Compustat / WRDS based dataset for the project “Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE” ends 2017-09. This project builds a data set which is starting even before 1990 and is valid up to the latest download date.

## Motivation
I'm interested in AI based value invest.
The paper [Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE](https://arxiv.org/abs/2511.12129) describes an approach which surpasses the S&P 500 by a significant margin.  <br>
The code is available on GitHub: https://github.com/AI4Finance-Foundation/Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE  <br>
The dataset provided ends in 2017-09.  <br>
This project builds a data set which is starting even before 1990 and is valid up to the latest download date.

## QuickStart
The notebook was developed for windows but should work under Linux as well.

I created a Conda environment based on this command:
```shell
conda create -n DRS-dataset-builder python numpy pandas requests ipykernel openpyxl
pip install yfinance
pip install pyarrow
```

If you would like to use the same packages, use this command to create the environment from the provided yaml file:
```shell
conda env create --file DRS-dataset-builder.yml
```

The yaml file was created like this:
```shell
conda env export --no-builds > DRS-dataset-builder.yml
```

You need an API key for https://eodhd.com/ to run this code. 
For sure this is not for free.
During the development I signed up for the "ALL-IN-ONE package" which was €99.99/mo.


## Limitations
While implementing the features and comparing the values with the ones reported in the paper, I noticed two problems:
1: some features implemented in the paper are obviously wrong.
2: There are inconsistencies in the EODHD dataset.

The obviously wrong values are the following:
X2_EPS: I found out that the split adjustment is done twice. Therefor this value is correct for stocks without any split adjustment but starts deviating over time for all other stocks.
That's why the following features are deviating as well: X5_PE, X6_PS, X10_PB, X11_PCFO

There are different kinds of inconsistencies in the EODHD fundamentals: <br>
* Inconsistency between quarterly and yearly reporting.
* Intrinsic inconsistencies
* Gaps in the time sequence

Inconsistency between quarterly and yearly reporting: <br>
I would assume that the sum of quarterly data is equal to the yearly reported data.
Surprisingly, there are a lot of deviations. 
The table shows the number of deviations for different percentage thresholds: <br>

|                                  |     1 |     5 |    10 |   20 |   50 |   100 |
|:---------------------------------|------:|------:|------:|-----:|-----:|------:|
| netIncome                        |  7360 |  4436 |  3236 | 2216 | 1132 |   648 |
| totalRevenue                     |  8752 |  4812 |  3156 | 1792 |  672 |   272 |
| costOfRevenue                    | 14208 |  8552 |  6104 | 3976 | 1624 |   608 |
| grossProfit                      | 18396 | 12356 |  9844 | 7360 | 4348 |  2560 |
| operatingIncome                  | 18332 | 11904 |  8804 | 6184 | 3568 |  2136 |
| nonRecurring                     |  1720 |  1644 |  1580 | 1488 | 1284 |   436 |
| ebitda                           | 27784 | 18056 | 13472 | 8852 | 3956 |  1960 |
| totalCashFromOperatingActivities |  4656 |  3208 |  2528 | 1884 | 1120 |   572 |

As it is unclear if one (or more) of the quarterly values are incorrect or the yearly value is incorrect, all four values are counted as inconsistent.

Intrinsic inconsistencies: <br>
The fundaments are reported in a redundant way. 
For example: <br> 
grossProfit = totalRevenue − costOfRevenue <br>
operatingIncome = grossProfit - totalOperatingExpenses <br>

Gaps in the time sequence: <br>
A third limitation are gaps in the reported data but that is already known from the Compustat/WDRS dataset and must be handled by the system.
The data processing requires at least five years of history. As a consequence, each gap causes at least five years where the related stock can't be classified and therefore can't be traded.

Additional minor finding: <br>
For some stocks, the yearly reported fundamentals are not yearly data. This is for example the case for Ticker E (Company name is ENI) which has a financial year ending in December. 
Due to unknown reasons, for the years 2014, 2015, 2016 and 2017 the fundamentals are reported on March 31st. The reported values for these dates don't match the quarterly values and are no duplicates from the values reported in December.
For FDX (FedEx) the fiscal year ends in May. In the income statement I found additional data reported end of December which don't match the quarters.
For JEF (Jefferies Financial Group Inc) the fiscal year ends in November. On 2020-02-29 Balance sheet data is reported and on 2017-12-31 Income statement data.

For some stocks the quarterly reported fundamentals are not quarterly data. In the past it starts with yearly data and at some point in time switches to real quarters.
One example for this is AMCR: It starts at 1997-06-30, 1998-06-30 and so on. The first "real" quarter is 2012-09-30. Later on, there are several gaps (missing quarters) which require to be removed.



## Implementation

1: Section "Get List of all S&P 500 Historical Constituents" <br>
input: download  <br>
output:  1_SP500HistoricalConstituents.xlsx <br>
A list of current and historical S&P 500 constituent is downloaded from EODHD.
The output-list contains 822 tickers.
The amount is smaller than in the Compustat/WDRS dataset which includes 1096 tickers.

2: Section "Now do download based on SP500 Constituents list" <br>
input: 1_SP500HistoricalConstituents.xlsx and download <br>
output:  2_SP500HistoricalConstituentsDownload.xlsx <br>
Perform downloads Fundamentals, Dividends, Historical Splits and historical sock prices from four exchanges: 'US','XETRA','F','OTHER' which are stored in sub folders as separate excel and / or PKL files.
Not all data are available on EODHD. 
Links and status are stored in the output file.

3: Section "Check Download Consistency".  <br>
Input: 2_SP500HistoricalConstituentsDownload.xlsx <br>
Output: 3_SP500HistoricalConstituents_Consistent.xlsx <br> 
Check if all data was downloaded and calculate the common time span.
799 of 822 entries are valid. (Valid means: "ExchangeWithLongestCommonHistory" is not equal to "NotValid")

4: Section "Find GV-Keys based on ISIN" <br>
Input: 3_SP500HistoricalConstituents_Consistent.xlsx and download of DataFrame to map ISINs to GVKEYs
Output: 4_SP500HistoricalConstituents_Consistent_GVKEY.xlsx
Try to find the GV-Key for the ISIN (as ticker symbols are not unique for different providers and exchanges) For matching, I use a DataFrame form this project: https://github.com/Wenzhi-Ding/Std_Security_Code

5: Section "Find remaining GVKEYS based on Compustat/WRDS S&P 500 data set" <br>
Input: 4_SP500HistoricalConstituents_Consistent_GVKEY.xlsx, 5_MissingGVKEYs_Manual_ISINs and fundamental_final_table.xlsx <br>
Output: 5_SP500HistoricalConstituents_Valid.xlsx <br>
Match the remaining entries by the ticker from Compustat/WRDS data set.
Manual check is recommended as tickers are not unique over time and exchanges. Finally, the remaining values are corrected based on file 5_MissingGVKEYs_Manual_ISINs. 

6: Section "Make Finance Data generic" <br>
Input: 5_SP500HistoricalConstituents_Valid.xlsx and downloaded Fundamental data as JSON <br>
Output: 6_SP500HistoricalConstituents_Generic.xlsx and fundamental data as a DataFrame stored as pickle files. <br>
Downloaded JSON files are converted to one DataFrame.
Yearly data not matching the fiscal year are removed to reduce inconsistencies.

7: Section "Make Generic Price" <br>
Input: 6_SP500HistoricalConstituents_Generic.xlsx, Historical stock prices from EODHD and stock splits as JSON files <br>
Output: 6a_SP500HistoricalConstituents_Generic.xlsx, NonTradingDays.pkl, 1-sp500_adj_price_From_EODHD.csv and historical stock prices as a DataFrame stored as pickle files.  <br>
Split adjustment is done. All separate historical stock prices are fused to one DataFrame. All non-trading-days are identified.

8: Section "Remove duplicated GVKEYs" <br>
Input: 6a_SP500HistoricalConstituents_Generic.xlsx <br>
Output: 6b_SP500HistoricalConstituents_Generic.xlsx containing 793 <br>
There is the rare situation that the same data is contained twice in the data set.
The reason might be, that a company has shares with different rights. 
I keep the ones with the longest reported history.
6 entries are identified and removed.

9: Section "Correct financial data" <br>
Input: 6b_SP500HistoricalConstituents_Generic.xlsx, GroundTruth.xlsx <br>
Output: 7_SP500HistoricalConstituents_CorrectedGeneric.xlsx and corrected fundamentals as a DataFrame stored as pickle files. <br>

As such a large amount of data is inconsistent, I introduced this function.
For some data, I looked up the correct values and stored them in the ground truth file which is used for correction.
You are invited to enlarge the ground truth file. 

10: Section "Remove years with missing Quarters" <br>
Input: 7_SP500HistoricalConstituents_CorrectedGeneric.xlsx <br>
Output: 8_SP500HistoricalConstituents_ValidQuarters.xlsx replace corrected fundamentals as a DataFrame stored as pickle files. <br>
For some stock data has gaps in time.
As the training- and classification process requires consecutive quarters, all non-consecutive areas are removed.
(The data is labeled as invalid and not removed from the DataFrame)
This might cause a significant loss of time sequence for some stocks.

11: Section "Intrinsic consistency check" <br>
Input: 8_SP500HistoricalConstituents_ValidQuarters.xlsx and fundamentals DataFrames for each stock. <br>
Output: 9_SP500HistoricalConstituents_CleanGeneric.xlsx and cleaned fundamentals DataFrame for each stock as pickle files. <br>

This section removes fundamental data which is intrinsic not consistent.
For example: <br> totalRevenue − costOfRevenue = grossProfit or <br>
operatingIncome = grossProfit - totalOperatingExpenses <br>
A small percentual margin as allowed.
In case of larger deviation, all historical data is removed until only correct data remains.
This might remove a large amount of data, but the correction (Section 9) can reduce it.

12: Section "Calculate Features" <br>
Input: 9_SP500HistoricalConstituents_CleanGeneric.xlsx and cleaned fundamentals DataFrames for each stock <br>
Output: 10_SP500HistoricalConstituents_Features.xlsx and quarterly features dataframes for each stock <br>
Here all features are calculated which only require quarterly fundamental data and no (daily) stock price history.
This might be restructured in the future as the names of the features are not identical to the names needed later for the final dataset.

13: Section "Calculate Daily Features" <br>
Input: 10_SP500HistoricalConstituents_Features.xlsx, quarterly features and historical stock prices for each stock <br>
Output: 10_SP500HistoricalConstituents_Features.xlsx 00_AllFundamentalFeaturesEODHD_{YYYYMMDD}.xlsx and 00_AllFundamentalFeaturesEODHD_Clean_{YYYYMMDD}.xlsx <br>
This is the final step to generate the feature input required for the portfolio generation process.
The trading day is calculated for the quarterly data and then merged with the daily data. Afterwards the final features are calculated.
Again, a removal of data is done to ensure all features are available for each point in time. So, the full set of features for one quarter is removed when single features are missing.
Infinite vales are replaced as the classifier can't handle them.

14: Section "Check for NAN Values" <br>
Input: Cleaned fundamentals DataFrame from section above. <br>
Here I generated some statistics because NAN values are removed in the classifier part of the portfolio generation.
Therefor I tried to minimize NAN values as much as possible by choosing alternative inputs for feature calculation during the development.
As fundamental data has some intrinsic redundancies there are different ways to calculate the same feature. The final result should be identical.

15: Section "Check for INF Values" <br>
Input: Cleaned fundamentals DataFrame from section above. <br>
Here I generated some statistics because INV values can't be handled by the classifier part of the portfolio generation.
I needed this information during the development.

16: Section "Reduce features to joint features (Compustat/WRDS and EODHD inner join)" <br>
Input: 00_AllFundamentalFeaturesEODHD_Clean_{YYYYMMDD}.xlsx and fundamental_final_table.xlsx <br>
Output: 00_MutualFundamentalFeaturesEODHD_{YYYYMMDD}.xlsx and 00_MutualFundamentalFeaturesCompustat_{YYYYMMDD}.xlsx <br>
I want to find out if the portfolio generation performs as good as on the original data set.
Here I reduce both input data sets in a way that only stocks and dates remain which are included in both datasets.
The size of both data sets is identical.

17: Section "Check for only 4 quarters" <br>
Input: 00_AllFundamentalFeaturesEODHD_Clean_{YYYYMMDD}.xlsx <br>
During the development, I discovered that some stock had more than 4 quarters. So, they are identified here.
As the handling of this issue is implemented above, currently no remaining issues are found.
I decided not to remove this section for future updates. Maybe there is a reason for more than 4 quarters at some point in time in case a company is changing the fiscal year.

18: Section "Update SP500 reference" <br>
Output: 1-spx_price_From_Yahoo.xlsx <br>

S&P 500 historical daily prices are downloaded based on yahoo finance API to have a baseline for the statistical comparison of the generated portfolio.
I used yahoo finance API because I forgot to download this data from EODHD as long as I applied for an account.
In case someone sponsors an account, I will update it.



## Results (Portfolio Performance)

At first, I checked the performance of the portfolio comparing the results bases on stocks which are identical between the provided Compustat/WRDS dataset and the one generated from EODHD.
Both files contain 32178 rows of features for 459 different stocks <br>
The file "00_MutualFundamentalFeaturesCompustat_20261111" generates the following results:

| Metric | Mean-Var | Equally | Min-Var | S&P 500 |
|---|---:|---:|---:|---:|
| Start Value in million | 1.00 | 1.00 | 1.00 | 1.00 |
| End Value in million | 35.21 | 45.62 | 13.21 | 4.65 |
| Annualized Return | 0.174 | 0.188 | 0.123 | 0.072 |
| Annualized Standard | 0.19 | 0.22 | 0.16 | 0.18 |
| Sharpe Ratio | 0.86 | 0.80 | 0.70 | 0.33 |
| Start Date | 1995-06-01 | 1995-06-01 | 1995-06-01 | 1995-06-01 |
| End Date | 2017-09-01 | 2017-09-01 | 2017-09-01 | 2017-09-01 |

Now checking the same with the data set based on EODHD file 00_MutualFundamentalFeaturesEODHD.xlsx generates these results:

| Metric | Mean-Var | Equally | Min-Var | S&P 500 |
|---|---:|---:|---:|---:|
| Start Value in million | 1.00 | 1.00 | 1.00 | 1.00 |
| End Value in million | 44.14 | 90.72 | 26.57 | 4.65 |
| Annualized Return | 0.186 | 0.225 | 0.159 | 0.072 |
| Annualized Standard | 0.18 | 0.23 | 0.16 | 0.18 |
| Sharpe Ratio | 1.00 | 0.93 | 0.94 | 0.33 |
| Start Date | 1995-06-01 | 1995-06-01 | 1995-06-01 | 1995-06-01 |
| End Date | 2017-09-01 | 2017-09-01 | 2017-09-01 | 2017-09-01 |

Up to now, I can't explain why the results are so much better.
Most likely it's caused by the wrong features in the original data set, described above in section limitations.

In addition, the removal of features with more than 5% missing data causes slightly different features to be used for both data sets.
In sector materials, the two features X13_EM, X14_EVCFO are removed from the Compustat/WRDS dataset whereas all features are used for this sector in the EODHD dataset. So, the results from the ML-models are based on more inputs for the EODHD data set, increasing the likelihood for better results.

Finally, I checked the performance for a longer timeframe including the year 2020 with covid related crash:

The file "00_AllFundamentalFeaturesEODHD_Clean_20261111.xlsx" generates the following results:

| Metric | Mean-Var | Equally | Min-Var | S&P 500 |
|---|---:|---:|---:|---:|
| Start Value in million | 1.00 | 1.00 | 1.00 | 1.00 |
| End Value in million | 152.69 | 571.10 | 85.94 | 15.65 |
| Annualized Return | 0.174 | 0.224 | 0.152 | 0.092 |
| Annualized Standard | 0.18 | 0.21 | 0.15 | 0.16 |
| Sharpe Ratio | 0.93 | 1.00 | 0.94 | 0.49 |
| Start Date | 1995-03-01 | 1995-03-01 | 1995-03-01 | 1995-03-01 |
| End Date | 2026-09-18 | 2026-09-18 | 2026-09-18 | 2026-09-18 |

The performance of the equally weighted portfolio is with more than 22% on the same level as in the time span ending 2017. It's outperforming the S&P 500 significantly although the difference is a little bit smaller due to the better performance of the S&P500. (Here the S&P 500 has an annualized return of 9.2% whereas it had only 4.6% in the time span ending 2017.) 

## Thanks to

Warren Buffett, who inspired this by his ideas about fundamental analysis. <br>
[Hongyang Yang, Xiao-Yang Liu and Qingwei W](https://github.com/AI4Finance-Foundation) for sharing the repository for "A Practical Machine Learning Approach for Dynamic Stock Recommendation" on GitHub <br>
[Wenzhi Ding](https://github.com/Wenzhi-Ding) for providing and updating the data set for matching ISINs with GVKEYs <br>
[Lezrock1](https://github.com/Lezrock1) for the discussions on this project.
