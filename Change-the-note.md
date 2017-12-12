### Spelling
`tasker ch <note1> ch <note2> # <tag1>, <tag2>, ..., <tagN>`

### Action
If existing note was specified as a string, tasker will seek all the notes, 
that starts with that combination of symbols an all the notes will be changed.

### Example
`tasker ch problem # soon'
all the notes that contains word "problem" now have the tag "soon"

note1 can also be specified by ID. In that case system will seek all the notes,
trying to find the exactly correct note_id and chance only that note.

### Future
Maybe, it's reasonable to implement more universal command, that allow to change
a number of notes at once. For example:
'tasker ch problem, task # soon'
tag "soon@ is attached to all the notes that contains word "problem" or word "task".


