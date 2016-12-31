## Using Datalines Code:
ODS HTML FILE = "/folders/myfolders/Module-8-Datalines-onlywhale.html"; <br>
DATA marine; <br>
INPUT Name $ Family $ @; <br>
	IF Family = "shark" THEN DELETE; <br>
INPUT Length @@; <br>

DATALINES; <br>
beluga whale 15 <br>
dwarf shark 0.5 <br>
abc whale 60 <br>
basking shark 30 <br>
xyz whale 50 <br>
whale shark 40 <br>
gray whale 50 <br>
blue whale 100 <br>
killer whale 30 <br>
mako shark 12 <br>
; <br>
RUN; <br>
PROC PRINT DATA = marine; <br>
Title "---- With one @ for decision making and @@ for continue reading ---"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Using Infile Code:

ODS HTML FILE = "/folders/myfolders/Module-8-infile_onlywhale.html"; <br>
DATA marine; <br>
INFILE "/folders/myfolders/Sealife2.txt"; <br>
INPUT Name $ Family $ @; <br>
	IF Family = "shark" THEN DELETE; <br>
INPUT Length @@; <br>
RUN; <br>
PROC PRINT DATA = marine; <br>
Title "---- With one @ for decision making and @@ for continue reading ---"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Output:

<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">---- With one @ for decision making and @@ for continue reading ---</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.MARINE">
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
<th class="l header" scope="col">Name</th>
<th class="l header" scope="col">Family</th>
<th class="r header" scope="col">Length</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">beluga</td>
<td class="l data">whale</td>
<td class="r data">15</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">sperm</td>
<td class="l data">whale</td>
<td class="r data">60</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">humpback</td>
<td class="l data">whale</td>
<td class="r data">50</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">gray</td>
<td class="l data">whale</td>
<td class="r data">50</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">blue</td>
<td class="l data">whale</td>
<td class="r data">100</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">killer</td>
<td class="l data">whale</td>
<td class="r data">30</td>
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
