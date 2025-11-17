# Financial Market Data Downloader

This repository contains a Python-based tool to automatically fetch, aggregate, and structure historical market data for various financial assets (Stocks, Cryptocurrencies, ETFs, Mutual Funds, and Currencies) using Yahoo Finance.

## 📂 Files in this Repository

* **`python script crypto, stock, ETFs.ipynb`**: A Jupyter Notebook that contains the logic to:
    * Read a list of tickers from a CSV file.
    * Convert date ranges to UNIX timestamps.
    * Iterate through each ticker and scrape historical data (Open, High, Low, Close, Volume) from Yahoo Finance.
    * Handle download errors (e.g., 404 Not Found) gracefully.
    * Concatenate all data into a single, structured Pandas DataFrame.
* **`trackers.csv`**: The input configuration file containing the list of assets to track. It includes columns for:
    * `Symbol`: The ticker symbol (e.g., AAPL, BTC-USD).
    * `Type`: The asset class (Stock, Crypto, ETF, etc.).
    * `Logo`: URL to the asset's logo image.

## 🚀 Getting Started

### Prerequisites

You need to have Python installed along with the following libraries:

* **pandas**
* **jupyter** (to run the notebook)

You can install the necessary dependencies using pip:

```bash
pip install pandas notebook
