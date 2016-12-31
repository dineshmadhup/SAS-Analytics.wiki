## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-14-PROC-SORT-DESCENDING.html";
     DATA music;
     INFILE "/folders/myfolders/DataFiles/band.csv" DLM="," DSD MISSOVER;
     INPUT
		BrandName: $ 30.
		GigDate: MMDDYY10.
		EightPM
		NinePM
		TenPM
		ElevenPM;
     RUN;
     PROC SORT DATA=music;
     BY DESCENDING NinePM;
     PROC PRINT DATA=music;
     TITLE "Module-14-PROC-SORT-DESCENDING";
     Footnote "Spring 2016";
     RUN;
     ODS HTML CLOSE;

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-14-PROC-SORT-DESCENDING</td>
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
<td class="l data">Stop, Drop, and Rock-N-Roll</td>
<td class="r data">17536</td>
<td class="r data">34</td>
<td class="r data">62</td>
<td class="r data">77</td>
<td class="r data">91</td>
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
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Awesome Octaves</td>
<td class="r data">17515</td>
<td class="r data">17</td>
<td class="r data">28</td>
<td class="r data">44</td>
<td class="r data">12</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Catalina Converts</td>
<td class="r data">17562</td>
<td class="r data">56</td>
<td class="r data">.</td>
<td class="r data">65</td>
<td class="r data">34</td>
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
