View Data
============
This is a standalone command-line application to view information about the data in the .csv files.

To use it, run the script directly `python viewdata.py`.
This opens up a command line interface. Type *help* to get started.

The main function of *viewdata.py* are to track the correspondence between the indexes and the values of the data. For example, we might want to know which date the index "126" refers to, or we might want to know what index the date "25-12-2010" is at.

The functions **view <parameter> <index>** and **find <parameter> <value>** do exactly this.

Running Commands
------------
In the code, the commands are defined in the dictionary `commands`, near the bottom of the file.
For example, the definition for the 'load' command looks like this:
```python
'load': (getCompany, 'Load data, headers from a file (company)')
```
The load function accepts 1 parameter, the company name.
That means we can call the load function in the application this way, for example:
```
load XETA_TECHNOLOGIES_INC.csv
```

The Process
------------
How to load and view the data you want:

1. Use the **path** command to select the directory you want. (e.g. `path original`) to use the directory *data_*. Type an invalid directory to view the list of directories available.
2. Use the **load** command to load the data file (company) you want. Now the data has been loaded into the program.
3. To view the available parameters you can use, type **parameters**.
4. You can use these parameters for the **find** and **view** commands.

