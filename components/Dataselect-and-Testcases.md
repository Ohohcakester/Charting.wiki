Test Cases
============
Test cases refer to a set of groups we use to run algorithm tests on.
In the test cases, groups are referred to by index, and the company it comes from.

For example, the set of test cases *doubletopsfiltered.txt* is the set of all groups that match the Double Tops Filtered condition.

We use *dataselect.py* to generate test cases,
and we use *testcollection.py* to load test cases.
See the sections **Generating Test Cases with dataselect.py** and **Loading test cases with testcollection.py** for more information on how to create / load test cases.

#### Test cases look like this:
```
ACCELR8_TECHNOLOGY_CORP
57: 1158-1233 from 2008-08-01 to 2008-11-24
68: 1362-1437 from 2009-07-01 to 2009-10-26
ACCLAIM_ENTERTAINMENT_INC
10: 210-285 from 2001-06-01 to 2001-09-24
ACTIVCARD_CORP
21: 439-514 from 2004-11-01 to 2005-02-17
```

However, this is not the format that is read by *testcollection.py*.
We run the script *parsetests.py* on the above set of test cases to convert them to this format:
```
ACCELR8_TECHNOLOGY_CORP 57,68
ACCLAIM_ENTERTAINMENT_INC 10
ACTIVCARD_CORP 21
```

This format leaves only the useful information from the test cases:

1. The company name
2. The index of the group to use.

If there is more than one group index specified, it means that the company has multiple test cases. (e.g. multiple groups that meet the Double Tops Filtered condition)


Generating Test Cases with dataselect.py
------------
*dataselect.py* is used to filter out test cases to be used.
The main function used in dataselect.py is `findmatches(data, groups, choice = None)`
- **data** is the data dictionary
- **groups **is the list of groups derived from grouping.py
- **choice** is an optional parameter to choose which data selection method to use. If not specified, it defaults to the default choice `defaultChoice` specified in *dataselect.py*

##### Example Usage
```python
import parameters, grouping, dataselect, display

# Read file (parameters.py)
data, headers = parameters.readFile('data_/F_5_NETWORKS_INC.csv')
# Group up data (grouping.py)
groups = grouping.groupUp(data, data['Close'])
# Dataselect to filter test cases (dataselect.py)
matches = dataselect.findMatches(data, groups)
# Print group attributes (display.py)
for group in matches:
    display.printgroupattrs(group, data['Date'])
```


The `findmatches` function returns a list of matching groups. To see how this data can be extracted, refer to the function `runDataSelectOn(fileName)` in *analyse.py*. This function prints the results to standard output, which can be output to an external file.

As previously said, we can set *choice* to choose from different data selection methods.
The data selection methods are defined in `configureCriteriaOptions()`.
The choices are indexed by integer values, and each represents a different criteria that can be used to filter out groups.

### Dataselect Criteria
When configuring the Dataselect Criteria, we set the following parameters:

1. **criteriaFun**
    - The criteria function used to filter out groups that match a criteria.
    - an example is `breakHigh(0, 250)`
2. **criteriaType**
    - There are two main types of criteria: *byPoints* and *byIndividual*.
    - **byIndividual** is used when the function *criteriaFun* is a **individual** criteria function (explained below)
    - **byPoints** is used when the function *criteriaFun* is a **points** criteria function (explained below)
3. **singleTS**
    - Set to *True* if the function *criteriaFun* accepts single dataList as input. (e.g. `data['Close'])
    - Set to *False* if the function *criteriaFun* accepts the entire data dictionary as input.


### Criteria Functions
Groups can be filtered out using criteria functions. There are currently two types of criteria function:

1. **Individual Criteria Functions**
    - *Idea:* A filter criteria that operates per-group. Takes in a group individually, and decides whether or not to include it.
    - *Format:* `function(fulldata, startIndex, endIndex)`
    - where `startIndex`, `endIndex` refers to the indexes of the start, end points of the group.
    - *Returns:* *True* if the group is to be selected, *False* if the group is to be omitted.
    - See the function `randomMatch(probability)` for an example.

2. **Points Criteria Functions**
    - *Idea:* A filter criteria that operates per point. Takes in the full range of points in the data set, and decides which points to include. The points will later be used to decide the groups to include..
    - *Format:* `function(fulldata)`
    - *Returns:* A set of the points (by index) in the data which match the criteria.
    - Later on, we use these points to select groups by identifying the first group that contains each point. (The *byPoints* function does this)
    - See the function `breakHigh(markedPoints)` for an example.


Loading Test Cases with testcollection.py
-----------
We note that *testcollection.py* can only read test cases in the following format:
```
ACCELR8_TECHNOLOGY_CORP 57,68
ACCLAIM_ENTERTAINMENT_INC 10
ACTIVCARD_CORP 21
```
The only information provided in this format is the company name (which is also the filename of the data), and the group index.
Because only the group index is used, we note that there is a hidden assumption that the method used for grouping must be the same as that used when generating the test cases. (Because a different grouping can cause the indexes, or group contents to differ significantly)


Reading a Set of Test Cases
-----------
To read test cases, simply call the function `readTests(chooseCollection = None)` in *testcases.py*.
- If the variable **chooseCollection** is not specified, the collection `defaultCollection` will be used.
- The possible collections to choose from are specified in the dictionary `testCollectionChoices`. The keys of the dictionary are merely identifiers for the collections. Set *chooseCollection* to one of these identifiers to use that test case.
- For example, running `readTests('fyh')` will return the test collection for Five-Years High gorups.

##### Example Usage
```python
import testcollection, testalgos

testCases = testcollection.readTests('dtf')
testalgos.compareAlgorithmsWithData(testCases)
```

### Return Value
The return value a dictionary of testcases (fileName : groupIndexList), where fileName is the name of the file (company) used, and groupIndexList is the list of group indexes in the test case for that file.

For example, the above test cases will be returned in the following dictionary:
```python
{
    'ACCELR8_TECHNOLOGY_CORP': [57, 68]
    'ACCLAIM_ENTERTAINMENT_INC': [10]
    'ACTIVCARD_CORP': [21]
}
```
An example usage of this testcases dictionary is in *testalgos.py*, in the function `compareAlgorithmsWithData(testCases)`.
```python
testCases = testcollection.readTests()
testalgos.compareAlgorithmsWithData(testCases)
```


