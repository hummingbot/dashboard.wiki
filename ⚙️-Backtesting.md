## Description

Backtest strategies

## Scope

* ⚙️ Backtesting page
* Integration with Optuna framework

## Maintainers

* [cardosofede](https://github.com/cardosofede) (Discord: dardonacci)
* [tomasgaudino](https://github.com/tomasgaudino) (Discord: drupman)

## Tasks

- [ ]  Adapt the page to the standards for all pages
- [ ]  Design UI
    - Other edge cases?
- [ ]  Improve date time filter (now is dynamic so probably will be good to wrap all the filters in an st.form
- [ ]  Candles graph: once we load the data based on the initial filter, we have to show the candles. The problem is that streamlit gets really slow when it’s displaying more than x candles. The solution will be adding a limit of candles to show and pagination to move all over the time available.
- [ ]  The text annotations of PNL and base inventory change were removed since in a lower timeframe and as we don’t have maximum candles to display it was impossible to read. We should add them again and also evaluate the frequency that we are going to use to display the updates in the PNL and Base inventory change
- [ ]  Adapt the page to the standards for all pages

-----------------------------------------------------------------

Page structure:

- Page 1: Create
    - [x]  Select strategy type: according to selected option should fetch different type of templates
        - [x]  Directional (starting point)
        - [ ]  Market making (not now)
        - [ ]  Grid (not now)
        - [ ]  Etc..
    - [x]  Set strategy name
    - [x]  Press "Create" button
    - [x]  A code editor should appear with a specialized script
    - At this point you can edit the strategy code and...
        - [x] Manage (edit, delete) via file explorer all the experiments
        - [x] Edit your code in a VS Code editor with multiple tabs
        - [x] Save your changes

- Page 2: Optimize
    - [x] Create a study from an existing script (with optimization version label included)
    - [x] Run n trials with Optuna from an existing study
    - [x] Open Optuna dashboard
    - At this point you can edit the study code and...
        - [x] Manage (edit, delete) via file explorer all the studies
        - [x] Edit your code in a VS Code editor with multiple tabs
        - [x] Save your changes


- Page 3: Analyze
    - [x] Select Optuna database from "data/backtesting"
    - [x] Choose a study from the selected database
    - [x] Compare visually different trials depending on how much you can win/loss (net pnl pct vs max drawdown)
        - [x] User can see through a hover label the experiment results
        - [ ] User can see through a hover label the strategy / backtesting configs
    - [x] Choose a trial (every param will be set automatically)
    - [x] Change (if necessary) trial strategy parameters
    - [x] Set candlestick config: 
         - [x]  Add positions 
         - [x]  Add volume 
         - [x]  Add PnL
    - [x] Change (if necessary) trial backtesting parameters
         - [x]  Order amount 
         - [x]  Leverage 
         - [x]  Initial portfolio 
         - [x]  Time limit 
         - [x]  Take profit multiplier 
         - [x]  Stop loss multiplier
    - [x]  Press "Run backtesting button"
         - [ ]  Show visualizations (strongly based in trading view)
             - [x]  Market info: exchange, trading pair
             - [x]  General stats: start/end date, duration (hours), price change
             - [x]  Performance metrics: net pnl, total positions, % profitable, profit factor, max drawdown, avg profit, avg minutes, sharpe ratio
             - [ ]  More metrics? (brainstorming)
                 - [ ] Total volume   
             - [x]  PnL Over Time
             - [x]  Candlestick
                 - [ ] Paginated candlestick
             - [ ]  Long vs Short analysis
             - [ ]  Exit types
             - [ ]  Transactions table --> Export to csv?
             - [ ]  All metrics table --> Export to csv?

- Page 4: Analyze (TBD)