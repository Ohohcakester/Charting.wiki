Trading using Trading Measures
============
We use *tradingmeasures.py* if we want to apply trading strategies using predicted data to compute the amount of *return*.
The amount of *return* refers to the amount of money earned from trading as a ratio to the original amount of money. A value of **1** means that no money was lost or gained.

The main idea behind Trading Measures is using the amount of money earned to test the strength of a prediction. Given a fixed time interval *[a,b]*, suppose that the actual stock prices in this time interval is stored in an array **T**. Using our prediction algorithm and past data, we make a prediction of the stock prices in this interval *[a,b]*, and store it in an array **S**.
* **Note**: **S** should be computed without any knowledge of array **T**.
Now using the predicted array **S**, we create a trading strategy (generally a memo of which days to buy and when to sell), and then apply this trading strategy to the actual array **T** to see how much money we have managed to earn. Generally, the more money earned, the more accurate (or useful) the prediction is.

### computeWithFunOn
The main function to be called in *tradingmeasures.py* is `computeWithFunOn(sourceData, targetData, policyFun)`.
- *sourceData* refers to the predicted stock prices during the time interval.
- *targetData* refers to the actual stock prices during the time interval.
- *policyFun* is the **Trading Measure** used to create a set of buy and sell points from *sourceData*.
- *Returns:* The amount of **return** (money earned as a ratio to the starting money **1**).

##### Example Usage
```python
import parameters, grouping, similarity

# Read file (parameters.py)
data, headers = parameters.readFile('data_/F_5_NETWORKS_INC.csv')
# Group up data (grouping.py)
groups = grouping.groupUp(data, data['Close'])

# Suppose that we want to predict the values of data['Close'][150:225]
# Somehow make 10 predictions, 'prediction1, ... prediction10' of the values. (Each prediction is of length 75) And we store these predictions in a list "predictions".
predictions = getPredictions(data, groups) #somehow

# Use the "sellOrKeep" trading policy to compute the result.
# As sellOrKeep accepts only one dataList instead of 10, we average them first.
meanPrediction = tradingmeasure.averageData(predictions)
money = tradingmeasure.computeWithFunOn(meanPrediction, data['Close'][150:225], tradingmeasure.sellOrKeep)
```

### computeReturnForFullyKnownData
This is a function designed to test the theoretical effectiveness of the **Trading Measure** iteself. It is the same as running `computewithFunOn`, except that we set `sourceData = targetData`, in other words, we have a perfect prediction. We then use this to compute the amount of return.
- *data* refers to *targetData*, which will also be used as *sourceData*.
- The other arguments are the same as `computeWithFunOn`.


### computeWithStrategy
This is an experimental feature, and has not been properly tested. It is intended to be a more general version of `computeWithFunOn`. Instead of *policyFun* returning a set of buy and sell points (i.e. which days to buy/sell), it returns a "Strategy" function instead.

A **Strategy Function** is a more general type of Trading Strategy than **buy and sell points**, which uses both the predicted data and the current data up to the current day, to decide whether to buy, sell or do nothing on the current day. More information is given in the **Strategy Function** section.


Trading Measures
-------------
As said before, a trading measure is a function that takes in a the predicted data, and returns a strategy. Given an interval of length *n*, generally a trading measure takes in a single list of predicted data of length *n* as its input. However, there are now also trading functions that take in multiple lists of predicted data, each of length *n*, to compute a strategy.

As of now, there are three types of trading measure:

1. Trading Measures: Using Multiple DataLists
    - Input a set of dataLists for sourceData
    - Outputs a set of buy and sell points
2. Trading Measures: Using AverageData Only
    - Input a single dataList for sourceData
    - Outputs a set of buy and sell points
3. Trading Measures: Strategy
    - Input a set of dataLists for sourceData
    - Outputs a strategy function
    - *(Experimental)*



### Trading Measures: Using AverageData Only
These functions take in only a single dataList for *sourceData* from `computeWithFunOn`. Generally, this single datalist is the average of multiple dataLists. If you have a set of dataLists, you can preprocess them into a single dataList using the averageData function defined in *tradingmeasures.py*.

These trading measures are defined in the region `"""TRADING MEASURES: USING AVERAGE DATA ONLY"""`
* An example Trading Measure is `sellOrKeep`, which buys at the start and sells at the maximum valued index of *sourceData*.

##### Return Value: A Set of Buy and Sell points
This kind of return value is used by the function `computeWithFunOn`.
Thus, use the function `computeWithFunOn` when using these kinds of Trading Measures.

### Trading Measures: Using Multiple DataLists
These functions take in a set of dataLists for *sourceData* from `computeWithFunOn`.
Instead of using a single dataList of predicted data for *sourceData*, we use a list of dataLists, each with the same length as *targetData*.

* An example Trading Measure is `confidenceFilter`, which is not really a trading measure per say, but a function that takes in a "using averagedata only" trading measure, and outputs a modified trading measure (of type "using multiple datalists") that does not trade unless the standard deviation of the dataLists is below a certain threshold.

These trading measures are defined in the region `"""TRADING MEASURES: USING MULTIPLE DATALISTS"""`

##### Return Value: A Set of Buy and Sell points
This kind of return value is used by the function `computeWithFunOn`.
Thus, use the function `computeWithFunOn` when using these kinds of Trading Measures.


### Trading Measures: Strategy
*(Experimental)*
These functions have a different return value from the other two types of Trading Measures. Instead of returning a set of buy and sell points, it returns a strategy function, which can be used by the function `computeWithStrategy`. More information is given in the description for `computeWithStrategy` above.

These trading measures take in a set of dataLists as input (similar to Trading Measures: Using Multiple DataLists)

* An example Trading Measure is `buyingThreshold`, which uses the predicted data to make an estimate of the lowest the stock price can go in the actual data, to set a threshold. Then, if the predicted data predicts a rise in stock prices and the current value of the actual stock price goes below the threshold, it buys at that point and sells at the end of the prediction period.

These trading measures are defined in the region `"""TRADING MEASURES: STRATEGY"""`

##### Return Value: A Strategy Function
This kind of return value is used by the function `computeWithStrategy`.
Thus, use the function `computeWithStrategy` when using these kinds of Trading Measures.


Trading Strategies returned by Trading Measures
-----------
When trading, we start with $1, and we try to make as much money as possible using the following rules:
* When we buy, we trade in all of our current money for stocks, using the current stock price.
    - If we have $1, and the stock price is $2.5, we use our $1 to buy 0.4 stocks.
* When we sell, we sell all currently held stocks for money, using the current stock price.
    - If we have 0.4 stocks, and the stock price is $4, we sell all of our stocks and get $1.6.
So the game played is all about "When to buy" and "When to sell".


### Buy and Sell Points
This return value is a list/tuple that contains indexes in increasing order. The items in the list/tuple alternate between a buy and a sell point.

For example, the tuple `(0,5,23,74)` refers to:
- Buy at day 0.
- Sell at day 5.
- Buy at day 23.
- Sell at day 74.


### Strategy Function
This return value is a function that is run on each day, which uses both the predicted data and information of the actual stock prices up to the current date to decide we should buy, sell or do nothing on the current day.
- A **Strategy** is a `function(index, futureData)`.
- The input *futureData* is the future data up till the day being analysed **i**. (i.e. `futureData[0:i+1]`)
- The strategy function returns 3 possible values: [0, 1, -1]. **1** means buy, **-1** means sell, **0** means do nothing.

Thus these kinds of strategy function allow for more complex trading measures that use both current and predicted information.



