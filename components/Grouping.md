Grouping
==============
The main function you call in grouping is `groupUp(data, dataList)`.

A group is a small, fixed-size interval in the data. The data usually split into groups 
Refer to the definition of a "group" in the glossary in *Home.md*.

- The default group size used is **75**. To change this value, modify *groupSize* it in *constants.py*.
- Also, please change the value of **ma** in *constants.py* as well if you change *groupSize*.

A group is in the form `(startindex, endindex, data, index, conditionData)`
- **startindex** refers to the starting point of the group
- **endindex** refers to the ending point of the group
- **data** is a sublist of the dataList, representing the entire group (i.e. `dataList[startIndex:endIndex]`)
- **index** refers to the index of the group, in the list of groups output by the `groupUp` function.
- **conditionData** will be explained below in its own section.

groupUp(data, dataList)
-------------
To group up a dataList into groups, use the function `groupUp(data, dataList)`.
- **data** is the full data dictionary (which we use to extract the date etc)
- **dataList** is the dataList you want to group (e.g. `data['Close']`)

There is also an optional parameter, **minDay**, which indicates the first date to be considered in the grouping.
i.e. the data will be considered from day *minDay* onwards.

*groupUp* returns a list of groups. The indexes of the groups in the list is important.

The default behaviour of groupUp is to make groups of size `groupSize = 75` (endIndex - startIndex = 75), starting at the start of each month (the first available day in the first 7 days of the month) 

##### Example Usage
```python
import parameters, grouping, similarity

# Read file (parameters.py)
data, headers = parameters.readFile('data_/F_5_NETWORKS_INC.csv')
# Group up data (grouping.py)
groups = grouping.groupUp(data, data['Close'])
# Compute similarity score between the first and third groups. (similarity.py)
score = similarity.computeWith(groups[0], groups[2], [similarity.byMean], similarity.tsdist('sts'))
print(score)
```


conditionData
-------------
ConditionData is an experimental parameter for groups.
- The idea behind it is that sometimes, a group may meet a certain condition (e.g. broke a five-year-high, is a double top etc).
- If two groups both meet a condition, we want to give them a higher similarity score.

To use conditionData, instead of calling groupUp, we call `groupWithConditionData(*conditions)(data, dataList)`.
* conditions refers to a list of "condition" functions.
* This returns groups with the 5th entry containing conditionData.


##### Example Usage
```python
import parameters, grouping, similarity, dataselect

# Read file (parameters.py)
data, headers = parameters.readFile('data_/F_5_NETWORKS_INC.csv')
# Group up data (grouping.py)
groups = grouping.groupWithConditionData(dataselect.conditionBreakHigh, 
                                        dataselect.conditionDoubleTops,
                                        dataselect.conditionDoubleTopsFiltered)(data, data['Close'])
# Compute similarity score between the first and third groups. (similarity.py)
score = similarity.computeWith(groups[0], groups[2], [similarity.byMean], similarity.tsdist('sts'))
print(score)
```

#grouping.redefineGroupingConditions(dataselect.conditionBreakHigh, dataselect.conditionDoubleTops, dataselect.conditionDoubleTopsFiltered)

```

conditionData is represented by a tuple of boolean values. The boolean value at index i is True when the group meets condition i, and False when it doesn't.

If the regular `groupUp()` function is used, conditionData defaults to an empty tuple `()`.

In similarity computations, we give a much higher similarity score to groups with matching conditionData.

This is done so by adding a large constant (much higher than the usual range of similarity scores) to groups for each matching boolean in the conditionData tuple. In other words, matches in conditionData take priority over the usual similarity score computation.