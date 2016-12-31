## Using Datalines Code:


`ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-6-Freeway-Datalines.html"; <br>`
`DATA freeways; <br>`
`INPUT Type $ @; <br>`
	`IF Type = "surface" THEN DELETE; <br>`
`INPUT Name $ 9-38 AMTraffic PMTraffic; <br>`
`DATALINES; <br>`
`freeway 408                           3684 3459 <br>`
`surface Martin Luther King Jr. Blvd.  1590 1234 <br>`
`surface Broadway                      1259 1290 <br>`
`surface Rodeo Dr.                     1890 2067 <br>`
`freeway 408                           4583 3860 <br>`
`freeway 408                           2386 2518 <br>`
`surface Lake Shore Dr.                1590 1234 <br>`
`surface Pennsylvania Ave.             1259 1290 <br>`
`; <br>`
`Run; <br>`
`PROC PRINT DATA = freeways; <br>`
`TITLE "Module-6-Freeway-Data-Analysis"; <br>`
`Footnote "Spring 2016"; <br>`
`RUN; <br>`
`ODS HTML CLOSE; <br>`

## Using Infile Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-6-Freeway-Infile.html"; <br>
DATA freeways; <br>
INFILE "/folders/myfolders/Traffic.txt"; <br>
INPUT Type $ @; <br>
	IF Type = "surface" THEN DELETE; <br>
INPUT Name $ 9-38 AMTraffic PMTraffic; <br>
Run; <br>
PROC PRINT DATA = freeways NOOBS; <br>
TITLE "Module-6-Freeway-Data-Analysis"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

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