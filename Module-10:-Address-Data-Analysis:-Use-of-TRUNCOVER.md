## Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-10-Address-Data-TRUNCOVER.html"; <br>
DATA hoomeaddress; <br>
INFILE "/folders/myfolders/Address.txt" TRUNCOVER; <br>
INPUT <br>
		Name $ 1-13 <br>
		Number 15-18 <br>
		Street $ 20-37; <br>
; <br>
RUN; <br>
PROC PRINT DATA = hoomeaddress; <br>
TITLE "Module-10-Address-Data-TRUNCOVER"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-10-Address-Data-TRUNCOVER</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.HOOMEADDRESS">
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
<th class="r header" scope="col">Number</th>
<th class="l header" scope="col">Street</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">John Garcia</td>
<td class="r data">114</td>
<td class="l data">Maple Ave.</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Sylvia Chung</td>
<td class="r data">1302</td>
<td class="l data">Washington Drive</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Martha Newton</td>
<td class="r data">45</td>
<td class="l data">S.E. 14th St.</td>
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