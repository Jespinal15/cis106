## cat
-the cat command displays the contents of a file in the terminal.
-cat access.log shows the whole file
-cat -n shows the file with line numbers

## tac
-The tac command displays the contents of a file in reverse order last line first.
-tac access log, shows the "access.log' with the last log first.

## head
-The head command displays the first 10 lines of a file.
-head access.log will show the first 10 lines of the file
-head -n 1 access.log shows only the first line.

## tail
-The tail command displays the last lines of a file.
-tail access.log will display the last 10 lines of the file
-tail -n 1 access.log will show the last line only


## cut 
-The cut command extracts selected parts of a file.
-cut-d '' -f3 access.log -d sets the delimiter and -f selects the field


## sort
-The sort command orders lines in a file.
-sort -k3,3-o -k selects the field to sort by, -o saves the output and -r sorts in reverse

## wc
-The wc counts the lines, words and characters in a file.
-wc -l access.log will count only the lines in the file, if -w it will count only the words