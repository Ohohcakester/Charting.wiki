Similarity
===========
A core component of the ChartingAI is the computation of similarity scores between two groups.
The main function you can run in similarity.py is `compute(group1, group2)`.

`compute()` takes in two groups, and returns a float representing the similarity score of the two groups. The lower the similarity score, the more similar two groups are.

`compute(group1, group2)` uses the default similarity measure and normalisation function defined at the bottom of the *similarity.py* file.
An alternative is to call `computeWith(group1, group2, normalizeFuns, measureFun)` instead, where you specify your own normalisation functions and similarity measure.

##### Example Usage
```python
import parameters, grouping, similarity

# Read file (parameters.py)
data, headers = parameters.readFile('data_/F_5_NETWORKS_INC.csv')
# Group up data (grouping.py)
groups = grouping.groupUp(data, data['Close'])
# Compute similarity score between the first and third groups, using byMean normalisation and STS distance. (similarity.py)
score = similarity.computeWith(groups[0], groups[2], [similarity.byMean], similarity.tsdist('sts'))
print(score)
```

A similarity computation uses two main components:

1. Normalisation functions
2. A similarity measure



Normalisation Functions
-----------
A Normalisation function is a function (dataList -> dataList).
These are used to preprocess a dataList before a similarity computation.

### Examples of normalisation functions:

**byMean**: Normalises dataLists so that the dataLists have the same mean value.
- Does so by dividing each element by the mean of the dataList values.
    
**byFirst**: Makes the dataList values a ratio to the first value of the dataList
- Does so by dividing each value by the first value
- Consequently, the first value becomes 1.
    
Note that the input for `computeWith(group1, group2, normalizeFuns, measureFun)` is not a single normalisation function, but instead a list of normalisation functions.
* When multiple normalisation functions are input, they are applied in order.
* e.g. `normalizeFuns = [byMean, byFirst]` would first normalise the dataLists by mean, then normalise by first, before computing the similarity.

Normalisation functions are implemented in the region `""" NORMALIZATION FUNCTIONS """`



Similarity Measures
-----------
A similarity measure takes in two dataLists, and outputs a floating point score.
The lower the score, the more similar the two dataLists are.
Perhaps a more accurate term would be "distance measure", as it measures some sort of "distance" between the two dataLists.

Similarity measures are implemented in the region `""" SIMILARITY MEASURES """`

Most of the similarity measures are taken from the R package **'TSdist'**.
To access these similarity measures, use the function `tsdist(measureName, *args, **kwargs)` in *similarity.py*.
An example usage is `similarity.tsdist('dtwDistance')`, which returns a `function(dataList1, dataList2)`, that computes the DTW distance between two dataLists.
Refer to the TSdist documentation for a description of the similarity measures offered by the R package.

Some similarity measures in the TSdist package require additional parameters. These parameters can be specified in the arguments of `tsdist(measureName, *args, **kwargs)`.
Examples can be found in the large similarity measure dictionary seen in *testalgos.py*.



Data Repair Functions
-----------
This is deprecated.
- The original intention of data repair was to fill in holes in stock data. If there were dates with missing stock data, data repair would fill in those gaps.
- Data repair makes use of the also deprecated bitmap component of groups.
- A bitmap is a set of boolean values, meant to represent which days of the month are represented in the given data, and which are not.



