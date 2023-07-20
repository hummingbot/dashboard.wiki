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
    - Databases without trades
    - Database corrupt files (I've tried to dump a database during an open order and I got an error) 
    - Other edge cases?
- [ ]  Improve date time filter (now is dynamic so probably will be good to wrap all the filters in an st.form
- [X]  Candles graph: once we load the data based on the initial filter, we have to show the candles. The problem is that streamlit gets really slow when it’s displaying more than x candles. The solution will be adding a limit of candles to show and pagination to move all over the time available.
- [ ]  The text annotations of PNL and base inventory change were removed since in a lower timeframe and as we don’t have maximum candles to display it was impossible to read. We should add them again and also evaluate the frequency that we are going to use to display the updates in the PNL and Base inventory change
- [ ]  Adapt the page to the standards for all pages


DRAFT SECTION
- Auto-resample first loading candles according to candles_per_page variable
- Tab 1: General performance
- Tab 2: Bot live streaming?