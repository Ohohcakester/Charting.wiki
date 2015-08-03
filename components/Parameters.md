Parameters
===========
The script parameters.py is used for reading data files into a data dictionary.

In a set of data, there are multiple parameters.
Each parameter corresponds to a list.
- Examples are 'Close', 'Open', etc.


##### Example Usage
```python
import parameters

# Read file (parameters.py)
data, headers = parameters.readFile('data_/F_5_NETWORKS_INC.csv')
print(data)
```

As explained in howtouse.txt, the main function called in parameters.py is `parameters.readFile(fileName)`. This function takes in a filename as a string, and reads the data from the file into a dictionary containing each of the parameters.
For example:
```python
data =
{
    'Low': [18.08, 19.16, 17.36, ...]
    'High': [19.97, 19.88, 17.89, ...]
    'Close': [19.64, 19.69, 17.54, ...]
    ...
}
```

Changing Parameter Formats
-----------
The default parameters are read directly from the file, and are often assumed to include the following:
* *'Date', 'Open', 'High', 'Low', 'Close'*

By default, these parameters are read in as strings. However, for the data to be useful, we need 'Date' to be date objects, 'Open', 'High', 'Low', 'Close' to be floats.
Therefore, we first need to convert these parameters into the correct formats.

In the region `""" Configure Parameters - START """`, we can find the lines of code that do these conversions.

### convertFormat
The function `convertFormat(headerName, fun)` is used to do these conversions.
From the documentation of convertFormat, we have:
- Uses the function fun to convert a data type from one format to another.
- e.g. convertformat('Close', float) converts all entries in data['Close'] from string to float.

We can use other functions instead of float as well.
- float is a function that maps a (string -> float).
- We can define more mapping functions under the region `"""DIRECT MAP FUNCTIONS"""`.
- Refer to the function "mapDateToDay" as an example.


Creating new Parameters
-----------
In addition to modifying existing parameters, we can create new parameters as well.
You can use any of these functions to generate additional parameters:
- createformat(headerName, source, fun)
- applyFixedParameter(headerName, fun)
- applyVarParameter(headerName, inputs, fun)

**createformat** uses a function that maps a single value to a single value to create a new parameter `data[headerName]`
**applyFixedParameter** uses a function that creates a new list of values from the data dictionary, and saves it as the parameter `data[headerName]`. The new list must be the same length as all the other lists.
**applyVarParameter** uses a function that creates a new list of values from the data dictionary, using the specified data types in inputs (e.g. `['Close', 'Open']`). The new list is saved as the parameter `data[headerName]`, and must be the same length as all the other lists.

* Direct Map functions that can be used by convertformat and createformat are  defined in the region `"""DIRECT MAP FUNCTIONS"""`
* Fixed Parameter Map functions that can be used by applyFixedParameter are defined in the region `"""FIXED PARAMETER MAP FUNCTIONS"""`
* Variable Parameter Map functions that can be used by applyVarParameter are defined in the region `"""VARIABLE PARAMETER MAP FUNCTIONS"""`

See the respective regions for examples.
Note: some of the functions defined in the regions are wrapper functions (decorators) that return a map function. (e.g. `averageLast(10)` )

