Verification
===========
Verification is a more rigorous routine used to verify the effectiveness of the algorithm in trading. In a way, it is similar to *testalgos.py*, but is more rigorous at the cost of efficiency.

As Verification is designed to be standalone, it is run by running the script *verification.py* directly.

Verification is designed to not depend on functions from *grouping.py* and *testalgos.py*, instead reimplementing much of the functionality, in a similar but more rigorous way.

The key difference in Verification from *testalgos.py* is the procedure used.


Verification Procedure
===========
The main function called for verification is `verify(fileName, todayIndex)`. This function takes in two parameters, and returns a tuple containing the results of the verification.
* **fileName** refers to the file you wish to run the verification on.
 - An example is `XETA_TECHNOLOGIES_INC.csv`.
* **todayIndex** refers to the index of the current day.
 - This index is numeric. To find out which date this index refers to for a company, use *viewdata.py*.
Suppose that *todayIndex* refers to the date *7 Jan, 2010* in the file `XETA_TECHNOLOGIES_INC.csv`. In this case, the `verify(fileName, todayIndex)` function will simulate the perspective of a trader on the date *7 Jan, 2010* for the company *XETA_TECHNOLOGIES_INC*.

To do this, after the stock data is read into the *data* dictionary using *parameters.py*, the data is split into "Known Data" and "Future Data" from the perspective of someone living in the day referred to by *todayIndex*.

Two dictionaries are created as a result: **knownData** and **futureData**. Both contain the same keys as the original *data* dictionary, but have truncated dataLists instead.
- **knownData**'s dataLists are truncated from the start index to the current day, inclusive (i.e. `[:tomorrowIndex]`, where `tomorrowIndex = todayIndex + 1`)
- **futureData**'s dataLists are truncated from the current day, to "*predictSize*" days later. (i.e. `[tomorrowIndex:tomorrowIndex+predictSize]`), where *predictSize* is a configurable parameter which determines how far into the future, in terms of trading days, you plan to predict.

Now, using *knownData*, we call `decideStrategy(knownData)` to create a strategy. Next, we run the strategy on *futureData* using `applyStrategy(strategy, futureData)`, which computes the amount of earnings by simulating a trader using the strategy, to compute the amount of money made at the end of the prediction period.


#### Possible Points of Failure:
* **parameters.py**. Ensure that the data dictionary is read correctly (not in reversed order, for example), and for self-defined parameters, that no parameter data uses information from the future to be generated.


Strategy Function
-----------
The strategy function is similar to the strategy functions defined in *tradingmeasure.py*. The strategy function is run on each day of *futureData*, in ascending order, and the return value indicates whether the trader should buy, sell or do nothing on the current day. A strategy function `strategy(i, futureData)` takes in two parameters, **i** and **futureData**, and returns either 1, -1, or 0.
* **futureData** refers to a dataList of the stock prices ('Close') in futureData, up to and including day **i**.
* **i** refers to the index of the current day in *futureData*.
* **Returns**, **1** means "Buy today", **-1** means "Sell today", and **0** means "Do nothing".


Apply Strategy Function
-----------
This function computes the amount of money earned from applying the strategy. This function should not be changed when reconfiguring *verification*.


Decide Strategy Function
-----------
This function uses *knownData* to create a strategy function. This function can be modified freely to change the strategy used in the verification. This function should return a strategy function in the format defined above.

A useful helper function is `createStrategyFromPolicy(sourceData)`, which converts the trading measure defined in the config into a strategy function in the format defined above.

More information about configuration is given below.


Configuration
------------
The configuration for *verification.py* is done in a separate file, *verificationconfig.py*. The default values are configured in the `__init__` function of the `TradingConfig` class.



Random Verification (Control Value)
------------



Charting
------------
