Need a universal function, that parses user requests and pass the string to a specialized inner function (depending on commands, mentioned in the user string).

This special function should include:
1. General check if input is correct (Here I doubt that this is: a) necessary b) implementable);
2. Defining the first word (user command);
3. Navigating through dictionary of commands available to define one (exactly one), that is appropriate;
4. Launching the function associated with this command (mentioned as value for key, in Python terms).