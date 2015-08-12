Test Algos
============
This script is used to test algorithms.
We test for three things:

1. LpScore - How close, in terms of euclidean (LP-2) distance is the predicted value to the actual future data?
2. RankScore - What is the ranking of the predicted group compared to other groups in terms of similarity to the actual future data?
3. Money - Using a trading measure to earn money using the predicted data, how much money does it earn? (as a ratio to the starting amount)

The main function to be run is `compareAlgorithmsWithData(testCases)`. See the corresponding section below for an explanation and example.
This function prints out test results to a text file. The name of the text file is defined at the top of *testalgos.py*, in the variable *testOutputFilename*.

The output is in the following format (separated by tabs)
```
sts     8914.943219444027       18.989226519337016      1.088791001277005
edr_025 9011.639569576166       26.152762430939223      1.019265775351916
erp_01  9135.947140062055       24.10469613259669       1.0170952788828873
```
* The first column is the algorithm.
* The second column is the LpScore.
* The third column is the RankScore.
* The fourth column is the Money earned.
* (If there is a fifth column, it is the standard deviation of the money earned)
 - This format is defined in the function `computeAverageResult(results)`, and can be changed by changing its return value.

testAlgo(algo, target)
--------------
The main function in this script is `testAlgo(algo, target)`.
algo refers to a similarity measure,
target refers to the index of the group to test from.
    - e.g. if we test using the group at _index 121_, we will use information from groups at index 0 to 121 to predict the values of the group at _index 121 + <const.ma>_.
    - *<const.ma>* is from *constants.py*, and **"ma"** stands for "months after". It is currently at a fixed value of 4. i.e. we try to predict the group at *index 125*.
    - The reason we don't use *ma = 1* is that each group defaults to a length of *groupSize = 75*. 75 is around 3.5 months. We choose *ma = 4* as it refers to the first group that does not overlap with the target group.

There are two other functions that can be called to run tests.

##### Return Value
The results are returned as a tuple `(LpScore, RankScore, Money)`


compareAlgorithms(fileName)
--------------
Tests all the algorithms in the dictionary "algosToTest", using the company stock data stored in file fileName.
The results are printed.


##### Example Usage
```python
import testalgos

compareAlgorithms('data_/F_5_NETWORKS_INC.csv')
```

compareAlgorithmsWithData(testCases)
--------------
Tests all the algorithms using the group indexes specified in the test cases.
For example, we can run the algorithm tests on all double-top groups.

The parameter testCases is a dictionary `{companyName => group index list}` that is the output of the function *readTests()* from *testcollection.py*.
Refer to *testcases.txt* for more information on test cases.

##### Example Usage
```python
import testcollection, testalgos

testCases = testcollection.readTests('dtf')
testalgos.compareAlgorithmsWithData(testCases)
```


RankScore computation
------------
Note: const.ma is currently set to 4. (4 groups/months ahead)

1. Start from target group (e.g. 121). Find the *<10>* closest groups by similarity. 
2. For each of the *<10>* groups at index Gi, find the group at *index Pi = Gi + <const.ma>*. These are the predicted groups.
3. Now rank all the groups by similarity to the group at the *target index + <const.ma>*.
4. Now average the ranks of each of the groups Pi according to the ranking in step 3. This is the rank score.



