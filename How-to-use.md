# Summary
In the detail section is the specific information about possible issues, script behaviour and format requirements as well as examples.
## Process
The script calculates the respective values for the given time intervals `(eg. given: (1,2); (3,4); need value at x=2. result (2,3))` for each graph. Then it calculates the total average of all the resulted graphs.
## Input
* The input needs to be a file of `.csv` format (it is supported by Excel and other programs). By default the script searches for a `data.csv` file but it might need to be changed in to a differently named file or a path in case some problems occur.
* Inside the .csv the columns should go one after another without spaces in between. Note that (by default) the decimals should use periods while the columns should be separated by comas (see detail section). The columns should go in pairs of 2 where the first one is the TIME/X value and the second one is the Y value. The fist line is supposed to be occupied a a numeration of the columns and will not be considered.
* Additionally there are values which are responsible for the "resolution" and the size of the output graph. They must be adjusted inside the script.
## Output
The script crates a "results.csv"
# Detail
