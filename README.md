# EODHD-DRS-dataset-builder
The long name of this project is "Building a Dataset for Dynamic-Stock-Recommendation based on EODHD API" The Compustat based dataset for the project “Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE” ends 2017-09. This project builds a data set which is starting even before 1990 and is valid up to the latest download date.

## Motivation
I'm interested in AI based value invest.
The paper "Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE" describes an appproach which surpasses the S&P 500 by a significant marging.  <br>
The code is availabe on GitHub: https://github.com/AI4Finance-Foundation/Dynamic-Stock-Recommendation-Machine_Learning-Published-Paper-IEEE  <br>
The dataset provided ends in 2017-09.  <br>
This project builds a data set which is starting even before 1990 and is valid up to the latest download date.

## Quickstart
The notebook was developed for windows but should work under linux as well.

I created a conda environment based on this command:
```shell
conda create -n DRS-dataset-builder python numpy pandas requests ipykernel openpyxl
```

If you would like to use the same packages, use this commad to create the environment from the provided yaml file:
```shell
conda env create --file DRS-dataset-builder.yml
```

The yaml file was created like this:
```shell
conda env export --no-builds > DRS-dataset-builder.yml
```
## Limitations
While implementing the features and comparing the values with the ones reported in the paper  I noticed two problems:
1: some features implemented in the paper are obviously wrong.
2: There are inconsistencies in the EODHD dataset.

The obviously wrong values are the folloing:
X2_EPS: I foud out that the split adjustment is done twice. Therefor this value is correct for stocks without any split adjustment but starts deviation over time for all other stocks.
X5_PE:
X6_PS:
X10_PB
X11_PCFO
...


There are differnet kind of inconsistencis in the EODHD fundamentals.
The most obvious is that sometimes the reported quarterly values do not sum up to the annual values.
In the full dataset I found ... cases of this kinf for inputs which are needed to calculate the features.

Another kind if inconcictency is a kind of intrinsic one:
The fundaments are reported in a redundant way. 
For example ... can be calculated in the following way.
This condition is violated ... times.

A third limitation are gaps in the reported data but that is already known from the compustat dataset and must be handled by the system.
Neverthelss, sporadic gaps for some points in time might case an entry to be deleted. As a consequence, the related stock can't be classifided and therefore can't be traded at that point in time.

For some stocks the quarterly reported fundamentals are not quarterly data. In the past it start with yearly data and at some point in time switches to real Quarters.
One example for this is AMCR: It starts at 1997-06-30, 1998-06-30 and so one. The first "real" quarter is 2012-09-30. Later on there are several gaps (missing quarters) which require to be removed.

For some stocks years reported fundamentals are not yearly data.  This is for example the case for Ticker E (Company name ist ENI) which has a financial year ending in december. 
Due to unknown reasons there are yearls fundamentals reported on march 31st for the years 2014, 2015, 2016 and 2017. The reported values for these dats don't match the quarterly values and are no duplicates from the values reported in december.
For FDX (FedEx) the fiscal year ends in May. In the income statement I found additional data reported end of december which don't match the quarters.
For JEF (Jefferies Financial Group Inc) the fiscal year ends in November. On 2020-02-29 Balance sheet data is reported and on 2017-12-31 Income statement data.



## Results

At first I checked the performance of the portfolio comparing the results bases on stock which are identical between the provided Compustat dataset and the one generated from EODHD.
Both files contain 32178 rows of features for ... stocks  <br>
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

Up to now I can't explain why the results are so much better.
I realized that some featrues in the compustat dataset were wrong. 
There problems were fixed. For example the split correction seems so be applied twice sp P/E ratio deviated for stocks with a split history.

In addition, the removal of features with more than 5% missing data causes slightly different features to be used for both data sets.
In sector materials the two features X13_EM,X14_EVCFO are removed from the compustat dataser whereas all features are used for this sector in the EODHD dataset. So the results from the ML-models are based on more inputs for EODHD increasing the likelyhood for better results.

Finally I checked the performance for a longer timeframe including the year 2020 with covid related crash:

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
