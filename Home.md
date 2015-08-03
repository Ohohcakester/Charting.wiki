How To Use
===========

* See the [Script Info](../Script-Info) page for a short description of what each python script does.
    - It is also a good summary of all the features of this set of scripts.
* See the [Dependencies](../Dependencies) page for a list of dependencies.

The main file is **analyse.py**. It is used to call the other python scripts.
The main function in *analyse.py* looks like this:
```
def main():
    choice = 1

    options = {
        0:runTests,
        1:runDataSelect,
        2:runVisualise,
        3:weightoptimisation.optimise,
        4:findDoubleTops,
        5:viewGraph,
    }
    options[choice]()
```
By setting the **choice** variable, we can choose which function we want to run.

We can then run *analyse.py* directly:
```
python analyse.py
```

For a further explanation on what these options are, look under the section **"How to analyse a data file"**.

For a summary of all the features in this set of scripts, refer to the [Script Info](../Script-Info) page.


How to read a data file
===========
ChartingAI understands the following .csv format for data files:
```
filename: COMPANY_NAME.csv
Date,Low,High,Close,Open,Volume
2011/05/26,18.08000,19.97000,19.64000,18.13000,862300
2011/05/27,19.16000,19.88000,19.69000,19.74000,503600
...
```

(Note that the data file is named by company)

Call the function `readFile(fileName)` in parameters.py to read a file into python.
`readFile(fileName)` returns `(data, headers)`,

where `data` is a dictionary in the following format:
```
{
    'Low': [18.08, 19.16, 17.36, ...]
    'High': [19.97, 19.88, 17.89, ...]
    'Close': [19.64, 19.69, 17.54, ...]
    ...
}
```
and headers is a list in the following format:
```
['Low', 'High', 'Close', ...]
```

These two items `data, headers` are used by the rest of the ChartingAI program.
Note that we often refer to the items in the list by index. For example, at index 2, we have Low = 17.36, High = 17.89, Close = 17.54.
To find out which entry corresponds to which index, you can use the viewdata.py command-line script.


Splitting up a larger data file into companies
------------
We are usually given data in this .csv format:
```
PERMNO,date,SICCD,COMNAM,CUSIP,BIDLO,ASKHI,PRC,VOL,RET,BID,ASK,SHROUT,OPENPRC,NUMTRD,RETX
10039,2000/08/01,7372,AT COMM CORP,00208K10,26.75000,28.43750,27.00000,900,0.000000,25.00000,27.00000,5414,26.75000,6,0.000000
```

This format contains a lot of unnecessary information (which can slow down parsing time), and is not split by company.
To split up this file, we can use splitter.py.
To run splitter.py, we simply run `python splitter.py`.
By default, it will split the file named 'alldata.csv'. Edit the first line of the python script to change the file to be split.




How to analyse a data file
===========
There are many types of analysis you can do on data.
Please refer to the 
Do note that "data" refers to the dictionary format defined above.
We can do the following:
* Test algorithm effectiveness on data (by computing Lp Score, Rank Score, Average Return etc)
    - Refer to documentation [TestAlgos](../Testalgos)
    - This uses testalgos.py
* (DataSelect) Group up the data, and filter out groups (by index) that match a condition, (e.g. double tops filtered, break five years high)
    - Refer to documentation [Dataselect-and-Testcases](../Dataselect-and-Testcases)
    - This uses dataselect.py
* Weight Optimisation (to determine the best selection of parameters (e.g. close))
    - Refer to documentation [Weight-Optimisation](../Weight-Optimisation)
    - This uses weightoptimisation.py
* Visualise Graphs
    - There are multiple visualisations that can be run.
    - These can be run from analyse.py
    - runVisualise: Runs the prediction algorithm, and prints the expected charts.
    - viewGraph: Displays a section of the graph, but displays multiple parameters (e.g. 'Running', 'DiffClose')



Other Parts of the documentation to refer to
===========
Parameters
-----------
- refer to [Parameters](../Parameters)
- Explains how parameters.py parses and converts data read from a text file into usable data for your algorithm.
- Explains how additional parameters can be created out of existing parameters.

Similarity
-----------
- refer to [Similarity](../Similarity)
- Explains how Similarity algorithms are called
- Explains the use of normalisation functions to normalise data before running similarity computations.

Grouping
-----------
- refer to [Grouping](../Grouping)
- Explains how the grouping system works, and what are "test cases", which depends on groups.

Test Cases (Related to Grouping)
-----------
- refer to [Dataselect-and-Testcases](../Dataselect-and-Testcases)
- Explains how test cases are generated and used.

Trading Measures
-----------
- refer to [Trading-Measures](../Trading-Measures)
- Explains how Trading Measures are used to compute returns.
- Explains the two different types of trading measures.

Verification
-----------
- refer to [Verification](../Verification)
- Explains how the entire verification system works.
- Verification is more stringent, more correct test of the trading algorithms' effectiveness.

Viewing Data
-----------
- refer to [Viewdata](../Viewdata)
- Explains how to use the viewdata.py command line program.


Glossary
===========
Terms
-----------
* parameters
    - Refers to 'Open', 'Close' etc. (the headers defined in parameters.py)
* group
    - A group is a small, fixed-size interval in the data. The data usually split into groups as the first step in our algorithm.
    - It is in the form `(startindex, endindex, data, index, conditionData)`
    - startindex refers to the starting point of the group
    - endindex refers to the ending point of the group
    - data is a sublist of the dataList, representing the entire group (i.e. `dataList[startIndex:endIndex]`)
    - index refers to the index of the group, in the list of groups output by the groupUp function.
* similarity measure
    - Inputs two groups
* algorithm
    - Refers to the whole process: readData, groupUp, computeSimilarity, get predicted data, apply trading measure.
* tradingMeasure
    - There are two types of trading measure. Both of them return a set of buy/sell points.
    - Type 1 [Using AverageData Only]: Input a single prediction dataList  which contains the average values of the set of <10> predicted dataLists.
    - Type 2 [Using DataLists]: Input a list containing all the <10> predicted dataLists. This version is more general as it allows you to compute standard deviation as well.
* strategy
    - A more general version of tradingMeasure. Currently only used in Verification.
    - Input a set of predicted dataLists
    - Returns a function that acts on a dataList (actual), which decides whether to buy or sell at any given point.
* known data
    - A term used in verification.
    - Given a certain "today date" Represents all past data up till the current date. (i.e. everything that is known to a person living in that date)
* future data
    - A term used in verification.
    - Given a certain prediction size n and a "today date", future data refers to actual the stock price data for the n days after the "today date". This data is not known to a person living in that date, and is used to test the effectiveness of an algorithm.

    
Variable Names
-----------
* data
    - Refers to the data dictionary
* dataList
    - Refers to an item in the data dictionary (e.g. `data['Close']`)
