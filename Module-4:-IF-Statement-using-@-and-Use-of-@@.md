## Using Datalines Code:

### Dataset: Pumpkin.txt

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-4-Exercise-Pumpkin.html"; <br>
DATA contest; <br>
INPUT Name $ 16. Age 3. +1  Type $1. +1 <br>
Date MMDDYY11. (Score1 Score2 Score3 Score4 Score5)(4.1); <br>
DATALINES; <br>
Alicia Grossman  13 c 10-28-2008 7.8 6.5 7.2 8.0 7.9 <br>
Matthew Lee       9 d 10-30-2008 6.5 5.9 6.8 6.0 9.1 <br>
Elizabeth Gracia 10 C 10-29-2008 8.9 7.9 8.5 9.0 8.8 <br>
Lori Newcombe     6 D 10-30-2008 6.7 5.6 4.9 5.2 6.1 <br>
Jose Martinez     7 d 10-31-2008 8.9 9.510.0 9.7 9.0 <br>
Brian Willams    11 C 10-29-2008 7.8 8.4 8.5 7.9 8.0 <br>
; <br>
RUN; <br>
PROC PRINT NOOBS DATA = contest; <br>
*FORMAT Date MMDDYY10.; <br>
TITLE "Module-4-Exercise"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Using Infile Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-4-Exercise-Pumpkin-infile.html"; <br>
DATA contest; <br>
INFILE "/folders/myfolders/Pumpkin.txt"; <br>
INPUT Name $16. Age 3.+1 Type $1.+1 <br>
Date MMDDYY10.(Score1 Score2 Score3 Score4 Score5)(4.1); <br>
RUN; <br>
PROC PRINT NOOBS DATA = contest; <br>
TITLE "Module-4-Exercise"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Output:


