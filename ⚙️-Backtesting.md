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

- Tab 1: Create strategy
    - Select strategy type: according to selected option should fetch different type of templates
        - Directional (starting point)
        - Market making (not now)
        - Grid (not now)
        - Etc..
    - Set strategy name
    - Press "Generate button"
    - A code editor should appear with class names replaced with the strategy name
    - At this point you can edit the strategy code and...
        - Copy and share your code without affecting streamlit behaviour
        - Save your script in the default path (/quants_lab/strategy/experiments/your_strategy_name.py)

- Tab 2: Modify strategy
    - Select script from default path (/quants_lab/strategy/experiments/)
    - Press "Open file" button
    - A code editor should appear with the selected file content
    - At this point you can edit the strategy code and...
        - Copy and share your code without affecting streamlit behaviour
        - Override your script in the default path (/quants_lab/strategy/experiments/your_strategy_name.py)

- Tab 3: Backtest
    - Select script from default path (/quants_lab/strategy/experiments/)
    - Set strategy parameters previously defined in StrategyExampleConfig
    - Set candlestick config: 
         - Add positions 
         - Add volume 
         - Add PnL
    - Set position config:  
         - Order amount 
         - Leverage 
         - Initial portfolio 
         - Time limit 
         - Take profit multiplier 
         - Stop loss multiplier
    - Press "Run backtesting button"
         - Show visualizations 
             - TBD