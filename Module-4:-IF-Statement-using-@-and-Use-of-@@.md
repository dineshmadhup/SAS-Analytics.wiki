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

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-4-Exercise</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.CONTEST">
<colgroup>
<col>
<col>
<col>
<col>
<col>
<col>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="l header" scope="col">Name</th>
<th class="r header" scope="col">Age</th>
<th class="l header" scope="col">Type</th>
<th class="r header" scope="col">Date</th>
<th class="r header" scope="col">Score1</th>
<th class="r header" scope="col">Score2</th>
<th class="r header" scope="col">Score3</th>
<th class="r header" scope="col">Score4</th>
<th class="r header" scope="col">Score5</th>
</tr>
</thead>
<tbody>
<tr>
<td class="l data">Alicia Grossman</td>
<td class="r data">13</td>
<td class="l data">c</td>
<td class="r data">17833</td>
<td class="r data">7.8</td>
<td class="r data">6.50</td>
<td class="r data">7.2</td>
<td class="r data">8.0</td>
<td class="r data">7.9</td>
</tr>
<tr>
<td class="l data">Matthew Lee</td>
<td class="r data">9</td>
<td class="l data">d</td>
<td class="r data">17835</td>
<td class="r data">6.5</td>
<td class="r data">5.90</td>
<td class="r data">6.8</td>
<td class="r data">6.0</td>
<td class="r data">9.1</td>
</tr>
<tr>
<td class="l data">Elizabeth Gracia</td>
<td class="r data">10</td>
<td class="l data">C</td>
<td class="r data">17834</td>
<td class="r data">8.9</td>
<td class="r data">7.90</td>
<td class="r data">8.5</td>
<td class="r data">9.0</td>
<td class="r data">8.8</td>
</tr>
<tr>
<td class="l data">Lori Newcombe</td>
<td class="r data">6</td>
<td class="l data">D</td>
<td class="r data">17835</td>
<td class="r data">6.7</td>
<td class="r data">5.60</td>
<td class="r data">4.9</td>
<td class="r data">5.2</td>
<td class="r data">6.1</td>
</tr>
<tr>
<td class="l data">Jose Martinez</td>
<td class="r data">7</td>
<td class="l data">d</td>
<td class="r data">17836</td>
<td class="r data">8.9</td>
<td class="r data">9.51</td>
<td class="r data">0.0</td>
<td class="r data">9.7</td>
<td class="r data">9.0</td>
</tr>
<tr>
<td class="l data">Brian Willams</td>
<td class="r data">11</td>
<td class="l data">C</td>
<td class="r data">17834</td>
<td class="r data">7.8</td>
<td class="r data">8.40</td>
<td class="r data">8.5</td>
<td class="r data">7.9</td>
<td class="r data">8.0</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemfooter">Spring 2016</td>
</tr>
</table><br>
</div>
</body>
</html>

