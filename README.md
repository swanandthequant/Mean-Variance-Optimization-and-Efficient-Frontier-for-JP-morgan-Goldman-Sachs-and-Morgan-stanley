# Mean Varirance Optimization & Efficient Forntier
## Methodology
This project works with stocks (JPM, MS, GS) to try out mean-varirance portfolio theory. The goal was to see how different portfolios perform on risk, return and Sharpe ratio, and to plot the efficient forntier with lots of random portfolos.

## Data Collection & Cleaning
1.Downloaded historical daily prices for JPM, Morgan Stanley, and Goldman Sachs using yfinance.

2.Did some quick cleaning, dropping nulls and fixing index, but might have missed edge cases.

3.Calculated daily returns and variance – sometimes variance shows up as zero for no reason.

## Exploratory Analysis
1. Plotted price charts for each stock, but some axis labels missing.

2. Made simple correlation heatmap to see how stocks relate, but didn’t name colors.

3. Checked basic stats: mean, std dev, Sharpe ratio for every stock, but maybe mixed up annual/daily values in places.

## Portfolio Building
1. Tried various portfolios:

2. Equal weights (33% each, but code has typo “Partfolio” in places).

3. Minimum variance portfolio (calculated but maybe bugs).

4. Portfolio with maximum Sharpe ratio (assumes 5% riskfree rate, hardcoded without logic).

5. Made 10,000 random portfolios, plotted the efficient forntier (typo “forntier”).

6. Printed summary stats and showed outputs, but some lines repeat results.

## Evaluation
1. Compared portfolios on return, variance, and Sharpe ratio, sometimes numbers look odd.

2. Looked at output tables to see which is “best”, but formatting can be messy.

3. Plots sometimes lack legend or proper axis info.

## Visualization
1. Price charts for each stock.

2. Efficient forntier plot: shows risk-return cloud.

## My Insights
1. Three stock portfolio shows basic points but can’t generalize to real portfolios.

2. Results depend on hardcoded weights, so trying new ideas is tough.

3. Sharpe ratio calc needs review, riskfree is always just assumed.

4. Suppressing warnings means missed problems if yfinance fails.

5. Efficient forntier is fun to plot, but could use more variety.

### Main takeaway: Mean-varirance shows theory well, but for practical use code needs more polish, more stocks, and better error checking.
## Note
This notebook is for learning/demo only. Please do not use as investment advice or copy as production code.
