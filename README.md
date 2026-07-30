# minimal-loading-animation
2 Line loading animation with spinner written in bash.
Used as less symbols as possible to write this (exept parts that are added for optimisation).
To use just download and run. You can try tweaking this if you are brave enough.


for anyone who wants to contribute:
Use as less symbols as possible. Exceptions are mentioned in rules before.
No logic change, the script should output the same animation no matter what code changes were made.
No useless variables, use as less declarations and if possible, just replace variable with the definition in line.
If a calculation is repeated at least twice, ignore the rule above and declare it as a variable.
If you are sure you need a new variable, name it after the next free alphabet letter, no 2 symbol names.
Optimise your code even if it will cost a few symbols more.
ALWAYS avoid repeated strings, replace something like "======" with printf "%*s" "6" "=", i know thats not better for optimisation but plain string is just uglier.



info:
track_length+bar_length frames bar journey with the length of 35 between the ends exclusively
speed of one full bar move being 0.105s
bar length 7
bar color the same as edge color
spinner changes his direction clockwise every 3 frame
