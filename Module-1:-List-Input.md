# Using Datalines

## Exercise-1: Code

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-1-EXERCISE-1.html"; <br>
DATA uspresidents; <br>
INPUT President$ Party$ Number; <br>
DATALINES; <br>
Adams F2 <br>
Lincoln R 16 <br>
Grant R 18 <br>
Kennedy D 35 <br>
; <br>
RUN; <br>
PROC PRINT DATA = uspresidents; <br>
TITLE "Module-1-Exercise-1";
FOOTNOTE "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Exercise-2: Code

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-1-EXERCISE-2.html"; <br>
DATA toads; <br>
INPUT ToadName$ Weight Jump1 Jump2 Jump3; <br>
DATALINES; <br>
Lucky 2.3 1.9 . 3.0 <br>
Spot 4.6 2.5 3.1 .5 <br>
Tubs 7.1 . . 3.8 <br>
Hop 4.5 3.2 1.9 2.6 <br>
Noisy 3.8 1.3 1.8 <br>
1.5 <br>
Winner 5.7 . . . <br>
; <br>
RUN; <br>
PROC PRINT DATA=toads; <br>
TITLE "Module-1-EXERCISE-2"; <br>
FOOTNOTE "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>


## Exercise-1: Output

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.USPRESIDENTS">
<colgroup>
<col>
</colgroup>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">President</th>
<th class="l header" scope="col">Party</th>
<th class="r header" scope="col">Number</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Adams</td>
<td class="l data">F2</td>
<td class="r data">.</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Grant</td>
<td class="l data">R</td>
<td class="r data">18</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Kennedy</td>
<td class="l data">D</td>
<td class="r data">35</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">

</table><br>
</div>
</body>
</html>

<br>

## Exercise-2: Output

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-1-EXERCISE-2</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.TOADS">
<colgroup>
<col>
</colgroup>
<colgroup>
<col>
<col>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">ToadName</th>
<th class="r header" scope="col">Weight</th>
<th class="r header" scope="col">Jump1</th>
<th class="r header" scope="col">Jump2</th>
<th class="r header" scope="col">Jump3</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Lucky</td>
<td class="r data">2.3</td>
<td class="r data">1.9</td>
<td class="r data">.</td>
<td class="r data">3.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Spot</td>
<td class="r data">4.6</td>
<td class="r data">2.5</td>
<td class="r data">3.1</td>
<td class="r data">0.5</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Tubs</td>
<td class="r data">7.1</td>
<td class="r data">.</td>
<td class="r data">.</td>
<td class="r data">3.8</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Hop</td>
<td class="r data">4.5</td>
<td class="r data">3.2</td>
<td class="r data">1.9</td>
<td class="r data">2.6</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Noisy</td>
<td class="r data">3.8</td>
<td class="r data">1.3</td>
<td class="r data">1.8</td>
<td class="r data">1.5</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">Winner</td>
<td class="r data">5.7</td>
<td class="r data">.</td>
<td class="r data">.</td>
<td class="r data">.</td>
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
