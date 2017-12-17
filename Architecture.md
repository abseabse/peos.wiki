So I need a better understanding of function interactions:

1. Input check
	Command string should be of an appropriate structure. There should be an initial codeword ("tasker"), then should go command (for instance, 'add') and there goes an appropriate input, finished by trailing tags.
	(Now I came to  the conclusion, that code is bad structured and is cannot be supported. So I should rearrange some things, what in particular not decided yet).
1. Convert input to dictionary
	That function I've already written, but there are some odd things (checks) that should be transferred to Initial check function.
1. Inner function layer
	There is a huge mess, as specific functions contain elements of input check and converting input to dictionary (I mean, the play the role of upper level intellectual code instead of small and "silly" operations).	