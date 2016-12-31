## Exercise-1 Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-3-Exercise-OnionRing.html"; <br>
DATA	sales; <br>
INPUT <br>
VisitingTeam$ 1-20 ConcessionSales 21-24 <br>
BleacherSales 25-28 <br>
OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40; <br>
DATALINES; <br>
Columbia Peaches     35  67  1 10  2   1 <br>    
Plains Peanuts      210      2  5  0   2 <br>   
Gilroy Garlics 	      151035 12 11  7 6 <br>       
Sacramento Tomatoes 124  85 15  4  9   1 <br>    
; <br>
RUN; <br>
PROC PRINT DATA=sales; <br>
TITLE "Module-3-Exercise" <br>
FOOTNOTE "SPRING 2016"; <br> 
RUN; <br>
ODS HTML CLOSE; <br>

## Exercise-2: Code

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-3-EXERCISE-2_OnionRing_INFILE.html"; <br>
DATA	sales; <br>
INFILE "/folders/myfolders/OnionRing.txt"; <br>
INPUT <br>
VisitingTeam$ 1-20 ConcessionSales 21-24 <br>
BleacherSales 25-28 <br>
OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40; <br>
RUN; <br>
PROC PRINT DATA=sales; <br>
OPTIONS NODATE; <br>
TITLE "Module-3-EXERCISE-2"; <br>
FOOTNOTE "SPRING 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Exercise-3: Code

DATA	sales; <br>
INFILE "/folders/myfolders/OnionRing.txt"; <br>
INPUT <br>
VisitingTeam$ 1-20 ConcessionSales 21-24 <br>
BleacherSales 25-28 <br>
OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40; <br>
RUN; <br>
PROC PRINT DATA=sales; <br>
OPTIONS NODATE; <br>
TITLE "Module-3-EXERCISE-3"; <br>
FOOTNOTE "SPRING 2016"; <br>
RUN; <br>

## Exercise-4: Code

DATA	sales; <br>
INFILE "/folders/myfolders/OnionRing.txt"; <br>
INPUT <br>
VisitingTeam$ 1-20 ConcessionSales 21-24 <br>
BleacherSales 25-28 <br>
OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40; <br>

RUN; <br>
PROC PRINT DATA=sales; <br>
TITLE "Module-3-EXERCISE-4"; <br>
FOOTNOTE "SPRING 2016"; <br>
RUN; <br>

## Exercise-5: Code

DATA	sales; <br>
INFILE "/folders/myfolders/OnionRing.txt"; <br>
INPUT <br>
VisitingTeam$ 1-20 ConcessionSales 21-24 <br>
BleacherSales 25-28 <br>
OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40; <br>
RUN; <br>
PROC PRINT DATA=sales; <br>
FOOTNOTE "Spring 2016"; <br>
RUN; <br>

## Exercise-1 Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-3-Exercise</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.SALES">
<colgroup>
<col>
</colgroup>
<colgroup>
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
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">VisitingTeam</th>
<th class="r header" scope="col">ConcessionSales</th>
<th class="r header" scope="col">BleacherSales</th>
<th class="r header" scope="col">OurHits</th>
<th class="r header" scope="col">TheirHits</th>
<th class="r header" scope="col">OurRuns</th>
<th class="r header" scope="col">TheirRuns</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Columbia Peaches</td>
<td class="r data">35</td>
<td class="r data">67</td>
<td class="r data">1</td>
<td class="r data">10</td>
<td class="r data">2</td>
<td class="r data">1</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Plains Peanuts</td>
<td class="r data">210</td>
<td class="r data">.</td>
<td class="r data">2</td>
<td class="r data">5</td>
<td class="r data">0</td>
<td class="r data">2</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Gilroy Garlics 	</td>
<td class="r data">15</td>
<td class="r data">1035</td>
<td class="r data">12</td>
<td class="r data">11</td>
<td class="r data">7</td>
<td class="r data">6</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Sacramento Tomatoes</td>
<td class="r data">124</td>
<td class="r data">85</td>
<td class="r data">15</td>
<td class="r data">4</td>
<td class="r data">9</td>
<td class="r data">1</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemfooter">SPRING 2016</td>
</tr>
</table><br>
</div>
</body>
</html>