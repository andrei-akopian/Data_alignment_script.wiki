# Summary
In the detail section is the specific information about possible issues, script behaviour and format requirements. I include an example of a "data.xlsx" file, the same data but in .csv format, and the result file of the same example.
## Process
The script calculates the respective values for the given time intervals `(eg. given: (1,2); (3,4); need value at x=2. result (2,3))` for each graph. Then it calculates the total average of all the resulted graphs.
## Input
* The input needs to be a file of `.csv` format (it is supported by Excel and other programs). By default the script searches for a `data.csv` file but it might need to be changed in to a differently named file or a path in case some problems occur.
* Inside the .csv the columns should go one after another without spaces in between. Note that (by default) the decimals should use periods while the columns should be separated by comas (see detail section). The columns should go in pairs of 2 where the first one is the TIME/X value and the second one is the Y value. The fist row is supposed to be occupied by a numeration of the columns and will not be considered(this can be adjusted).
* Additionally there are values which are responsible for the "resolution" and the size of the output graph. They must be adjusted inside the script.
## Output
The script crates a "results.csv". First there is going to be a number of original columns adjusted to the resolution, and the very LAST pair is going to be the combined average. 
# Detail
## Inputs/Settings
* ### Column headings/numeration handler
_Note that "File structure" section of the wiki covers many other important aspects of the inside of the .csv file._

The code does not consider the first line of the processed .csv file. It expects a column numeration to be there. Here is an example of what it would look like inside the .csv file:
```
x1,y1,x2,y2,x3,y3
1,2,1,3,1,4
2,2,2,3,2,4
```
(Note that on the end of each line there is a "\n", it is not visible in most text editors and the code handels it automatically with no issues. Nothing to worry about.) 
You can see the x-y numeration is present in both provided data.xlsx and data.csv files. Such numeration will also be (and is) present in the result.csv file (see Output section of the wiki page).
What to do if your file has a different numeration?

The script doesn't care about what is in the first line, so you can go and add a free(empty) line manually at the top of the .csv file (for files with no numeration). If the file has multiple lines of numeration at the top, ether delete a few manually so only one is left or change the code a little bit(see below). 

How many lines from the top of the incoming .csv file to ignore is determined by the value of the `offset_y` variable in line XX. Just change it to any other integer respectively. Currently it is set to 1 since it has to ignore exactly one line from the top of the file.

* ### Time intervals
The needed `times` (or resolution) is how frequent X-units are calculated (eg. every 1 min/ x-unit). This must be adjusted in line XX (on the uploaded version). The `times` list is a the list of all X-values the script should apply the formula to, these values are going to go into the "results.csv" result file. Currently there is a generator which makes a list from -50 to 50 (51 excluded) in intervals of 2 (-50,-48,...,48,50), but any method can be used.
```#generate times
times=[]
for i in range(-50,51,2):
  times.append(i)
```
* ### Filename/path/format
The name of the .CSV file needed to work with can be adjusted in line !insert. Currently the name is simply ```data.csv```(without quotation marks). Filename must be a string, pay attention to how python handles strings, some symbols/combinations might need to be notated specifically (eg. ```\'``` instead of ```'``` ). Most likely the whole path must be entered: use hotkeys/other tools to paste it between the quotation marks (eg. ```filename="/Users/me/Documents/data.csv"```)