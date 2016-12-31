## Using Datalines Code:


ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-6-Freeway-Datalines.html";
DATA freeways;
INPUT Type $ @;
	IF Type = "surface" THEN DELETE;
INPUT Name $ 9-38 AMTraffic PMTraffic;
DATALINES;
freeway 408                           3684 3459
surface Martin Luther King Jr. Blvd.  1590 1234
surface Broadway                      1259 1290
surface Rodeo Dr.                     1890 2067
freeway 408                           4583 3860
freeway 408                           2386 2518
surface Lake Shore Dr.                1590 1234
surface Pennsylvania Ave.             1259 1290
;
Run;
PROC PRINT DATA = freeways;
TITLE "Module-6-Freeway-Data-Analysis";
Footnote "Spring 2016";
RUN;
ODS HTML CLOSE;

## Using Infile Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-6-Freeway-Infile.html";
DATA freeways;
INFILE "/folders/myfolders/Traffic.txt";
INPUT Type $ @;
	IF Type = "surface" THEN DELETE;
INPUT Name $ 9-38 AMTraffic PMTraffic;
Run;
PROC PRINT DATA = freeways NOOBS;
TITLE "Module-6-Freeway-Data-Analysis";
Footnote "Spring 2016";
RUN;
ODS HTML CLOSE;

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-6-Freeway-Data-Analysis</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.FREEWAYS">
<colgroup>
<col>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="l header" scope="col">Type</th>
<th class="l header" scope="col">Name</th>
<th class="r header" scope="col">AMTraffic</th>
<th class="r header" scope="col">PMTraffic</th>
</tr>
</thead>
<tbody>
<tr>
<td class="l data">freeway</td>
<td class="l data">408</td>
<td class="r data">3684</td>
<td class="r data">3459</td>
</tr>
<tr>
<td class="l data">freeway</td>
<td class="l data">408</td>
<td class="r data">4583</td>
<td class="r data">3860</td>
</tr>
<tr>
<td class="l data">freeway</td>
<td class="l data">408</td>
<td class="r data">2386</td>
<td class="r data">2518</td>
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
