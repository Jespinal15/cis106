### Notes 7

# Wildcard
the * wildcard matches zero or more characters for example: ls downloads/* this list all the files in a given directory
ls downloads/f*txt. this list all the text files in a given directory that start with the letter "f".
Another useful example is ls *file* this will show all the files with the word file.

# Brace expansion
The brackets wildcard matches a single character in a range for example [!aeiou] matches everything except those vowels.
ls *[0-9]* it matches all the files that have at least one number