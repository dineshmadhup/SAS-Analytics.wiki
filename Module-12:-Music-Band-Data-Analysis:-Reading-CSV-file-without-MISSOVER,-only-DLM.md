## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-12-WITHOUT_MISSOVER.html";
     DATA music;
     INFILE "/folders/myfolders/DataFiles/band.csv" DLM=",";
     INPUT
		BrandName: $ 30.
		GigDate: MMDDYY10.
		EightPM
		NinePM
		TenPM
		ElevenPM;
     RUN;
     PROC PRINT DATA=music;
     TITLE "Module-12-WITHOUT_MISSOVER";
     Footnote "Spring 2016";
     RUN;
     ODS HTML CLOSE;

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-12-WITHOUT_MISSOVER</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.MUSIC">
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
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">BrandName</th>
<th class="r header" scope="col">GigDate</th>
<th class="r header" scope="col">EightPM</th>
<th class="r header" scope="col">NinePM</th>
<th class="r header" scope="col">TenPM</th>
<th class="r header" scope="col">ElevenPM</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Lupine Lights</td>
<td class="r data">17503</td>
<td class="r data">45</td>
<td class="r data">63</td>
<td class="r data">70</td>
<td class="r data">.</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">&quot;Stop</td>
<td class="r data">.</td>
<td class="r data">.</td>
<td class="r data">.</td>
<td class="r data">34</td>
<td class="r data">62</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">The Silveyville Jazz Quartet</td>
<td class="r data">17549</td>
<td class="r data">38</td>
<td class="r data">30</td>
<td class="r data">42</td>
<td class="r data">43</td>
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