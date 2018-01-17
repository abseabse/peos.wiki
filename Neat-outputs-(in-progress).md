# General information
There should be a function, that takes the output from tasker_tags() and tasker_get() and produces neat output.

The function should be customable to allow further development without complete rewrites of code.

TODO write examples.

# Parameters
1. Max overall width (in symbols);
1. Max column width (in symbol);
1. Column intervals.

Parameters are kept in a file options.txt in a separate group.
If there is no such a file, system will use default parameters from code.

# Input specification
1. Dictionary;
1. List of lists. First list contains column names, other lists contains rows of values.

# Procedure (in the first variant)
Step 0: Define 2 numbers - the longest key and the longest value.
Step 1: Define length of each column (of the two): if number is greater than Max column width, use 

