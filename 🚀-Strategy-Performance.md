## Description

Analyze a single-market bot's performance

## Scope

* Strategy Performance folder
* How strategy and config DB files are loaded

## Maintainers

* [rkc2000](https://github.com/rkc2000) (Discord: jamesPmagic)
* [tomasgaudino](https://github.com/tomasgaudino) (Discord: drupman)

## Tasks

*Please edit!*

- [ ] [WIP] Improve error handling -> over status property?
    - [x] Databases without trades
    - Other edge cases?
- [ ]  Improve date time filter (now is dynamic so probably will be good to wrap all the filters in an st.form
- [X]  Candles graph: once we load the data based on the initial filter, we have to show the candles. The problem is that streamlit gets really slow when it’s displaying more than x candles. The solution will be adding a limit of candles to show and pagination to move all over the time available.
- [ ]  The text annotations of PNL and base inventory change were removed since in a lower timeframe and as we don’t have maximum candles to display it was impossible to read. We should add them again and also evaluate the frequency that we are going to use to display the updates in the PNL and Base inventory change
- [ ]  Adapt the page to the standards for all pages

### Page Structure

If there aren't working and healthy databases:
    - [x] Show warning msg: "No trades have been recorded in the selected database
If there are:
- [x] Filters
    - [x] Select database to use
    - [x] Select config file to analyze
    - [x] Select exchange
    - [x] Select trading pair
    - [x] Select time range to analyze
- [x] Market Metrics
    - [x] Exchange
    - [x] Trading Pair
- [x] General Stats
    - [x] Start Date
    - [x] End Date
    - [x] Duration (hours)
    - [x] Price change
- [x] Performance
    - [x] Net PnL {Quote}
    - [x] Trade PnL {Quote}
    - [x] Fees {Quote}
    - [x] Total Trades
    - [x] Total Buy Trades
    - [x] Total Sell Trades
    - [x] Inventory change in Base Asset
    - [x] Total Buy Trades Amount
    - [x] Total Sell Trades Amount
    - [x] End Price
    - [x] Average Buy Price
    - [x] Average Sell Price
- [x] Candlestick
    - If there aren't records in MarketData:
        - [x] Show warning msg: "Market data is not available so the candles graph is not going to be rendered. Make sure you are using the latest version of Hummingbot and market data recorder activated.
    - If there are:
        - [x] Market Data Expander
            - [x] Interval selectbox
            - [x] Candles per Page
            - [x] Page Selector
            - [x] Candlestick with PnL and Base Inventory Change
- [x] Tables
    - [x] Expander with Trades table with Download Button
    - [x] Expander with Orders table with Download Button
    - [x] Expander with OrderStatus table with Download Button
