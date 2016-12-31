## Using Datalines Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-5-rainfal-Datalines.html"; <br>
DATA rainfal; <br>
INPUT City$ State$    NormalRain MeanDaysrain @@; <br>
DATALINES; <br>
Nome AK 2.5 15 Miami FL 6.75 18 Raleigh NC . 12 <br>
; <br>
RUN; <br>
PROC PRINT DATA = rainfal; <br>
TITLE "Module-5-rainfal-Datalines"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Using Infile Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-5-rainfal-INFILE.html"; <br>
DATA rainfal; <br>
INFILE "/folders/myfolders/Precipitation.txt"; <br>
INPUT City$ State$ NormalRain MeanDaysrain @@; <br>
RUN; <br>
PROC PRINT NOOBS DATA = rainfal NOOBS; <br>
TITLE "Module-5-rainfal-Data-Analysis"; <br>
RUN; <br>

## Output:

<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-5-rainfal-Data-Analysis</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.RAINFAL">
<colgroup>
<col>
</colgroup>
<colgroup>
<col>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">City</th>
<th class="l header" scope="col">State</th>
<th class="r header" scope="col">NormalRain</th>
<th class="r header" scope="col">MeanDaysrain</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Nome</td>
<td class="l data">AK</td>
<td class="r data">2.50</td>
<td class="r data">15</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Miami</td>
<td class="l data">FL</td>
<td class="r data">6.75</td>
<td class="r data">18</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Raleigh</td>
<td class="l data">NC</td>
<td class="r data">.</td>
<td class="r data">12</td>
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