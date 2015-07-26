Main Source Code
============
#### analyse.py
- **Purpose:** Main script. Redirects to other scripts.
- **Usage:** run this script

#### chartprinter.py
- **Purpose:** [Verification] Used by verification.py to output the predicted stock prices into a file.
- **Usage:** call this script's functions (called by verification.py only)

#### curvefitting.py
- **Purpose:** An attempt to fit polynomials / cubic spline curves to an existing chart to detect double tops etc. Runs separately from the other scripts.
- **Usage:** run this script.

#### dataselect.py
- **Purpose:** Used to classify groups (e.g. detect doubletops, five years high etc)
- **Usage:** call this script's functions

#### display.py
- **Purpose:** Used to plot graphs of the data.
- **Usage:** call this script's functions

#### generatechartfile.py
- **Purpose:** [Verification] chartprinter.py outputs .row files into a folder. Running generatechartfile.py takes these .row files from the folder and creates a .csv file from it.
- **Usage:** run this script

#### grouping.py
- **Purpose:** Used to divide up the data into groups.
- **Usage:** call this script's functions

#### parameters.py
- **Purpose:** Used to read stock price data from the file. Contains functions to convert string data to int, date, etc.
- **Usage:** call this script's functions
- **Important API functions:** parameters.readFile(fileName)

#### randomverify.py
- **Purpose:** [Verification] A verification script used to compute the average return from randomly buying.
- **Usage:** run this script or call this script's functions
- **Important API functions:** randomverify.verify(fileName, predictSize)

#### rbind.py
- **Purpose:** Used to bind R libraries so that they can be called from python.
- **Usage:** call this script's functions (currently called only from similarity.py)

#### similarity.py
- **Purpose:** Used to calculate similarity scores between groups
- **Usage:** call this script's functions
- **Important API functions:** similarity.computeWith(group1, group2, normalizeFuns, measureFun)

#### testalgos.py
- **Purpose:** Used to run tests on the effectiveness of algorithms.
- **Usage:** call this script's functions (generally called from analyse.py)
- **Important API functions:** testalgos.testAlgo(algo, target)

#### testcollection.py
- **Purpose:** Used to load a collection of test cases from the /testcases directory.
- **Usage:** call this script's functions
- **Important API functions:** testcollection.readtests(choice)

#### tradingmeasure.py
- **Purpose:** Contains functions to compute earnings using trading measures, and contains trading measures (functions) as well.
- **Usage:** call this script's functions
- **Important API functions:** tradingmeasure.computeWithFunOn(sourceData, targetData, policyFun, preprocessFun)

#### util.py
- **Purpose:** Various utility functions. Designed to be lightweight to import. (in contrast, importing something like similarity.py takes a long time)
- **Usage:** call this script's functions

#### verification.py
- **Purpose:** Main function for verification. Verification is more stringent, more correct test of the trading algorithms' effectiveness.
- **Usage:** run this script

#### verificationconfig.py
- **Purpose:** [Verification] Used to configure the verification script. Edit this file's parameters to change the settings before running verification.py.
- **Usage:** edit the variables to configure verification.py

#### viewdata.py
- **Purpose:** A standalone command-line program used to query information from the files.
- **Usage:** run this script

#### weightoptimisation.py
- **Purpose:** Used to run weight optimisation of the parameters (e.g. 'Close', 'Open', 'RunningAverage') using Particle Swarm Optimisation (PSO). (called from analyse.py)
- **Usage:** call this script's functions
- **Important API functions:** weightoptimisation.optimise()




In Directory: data_
============
#### splitter.py
Run to parse a downloaded .csv file, and split it into multiple files by company. Also converts the format into the format that is readable by parameters.py.

For example, it converts `data.csv` into `3_D_SYSTEMS_CORP_DEL.csv, 3CI_INC.csv, ... ,XETA_TECHNOLOGIES_INC.csv`




In Directory: testcases
============
#### parsetests.py
When a set of groups is selected by dataselect.py, it is output in this format:

doubletopsfiltered.txt
```
3_D_SYSTEMS_CORP_DEL
13: 277-352 from 2012-07-02 to 2012-10-17
18: 382-457 from 2012-12-03 to 2013-03-22
```

parsetests.py converts it to the following format:
```
3_D_SYSTEMS_CORP_DEL 13,18
```

Which is the format understood by testcases.py.

#### shuffle.py
A short script to shuffle the lines of a file, and print out the first 10 lines of the shuffled list. (to generate the truncated data for faster testing)