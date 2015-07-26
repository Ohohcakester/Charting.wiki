Test Cases
============
Test cases refer to a set of groups we use to run algorithm tests on.
In the test cases, groups are referred to by index, and the company it comes from.

For example, the set of test cases doubletopsfiltered.txt is the set of all groups that match the Double Tops Filtered condition.

We use dataselect.py to generate test cases,
and we use testcollection.py to load test cases.

# Test cases look like this:
ACCELR8_TECHNOLOGY_CORP
57: 1158-1233 from 2008-08-01 to 2008-11-24
68: 1362-1437 from 2009-07-01 to 2009-10-26
ACCLAIM_ENTERTAINMENT_INC
10: 210-285 from 2001-06-01 to 2001-09-24
ACTIVCARD_CORP
21: 439-514 from 2004-11-01 to 2005-02-17

However, this is not the format that is read by testcollection.py.
We run the script parsetests.py on the above set of test cases to convert them to this format:

ACCELR8_TECHNOLOGY_CORP 57,68
ACCLAIM_ENTERTAINMENT_INC 10
ACTIVCARD_CORP 21

This format leaves only the useful information from the test cases:
1. The company name
2. The index of the group to use.

If there is more than one group index specified, it means that the company has multiple test cases. (e.g. multiple groups that meet the Double Tops Filtered condition)


Generating Test Cases with dataselect.py
------------
dataselect.py is used to filter out test cases to be used.
The main function used in dataselect.py is findmatches(data, groups, choice = None)
- data is the data dictionary
- groups is the list of groups derived from grouping.py



Loading Test Cases with testcollection.py
------------


