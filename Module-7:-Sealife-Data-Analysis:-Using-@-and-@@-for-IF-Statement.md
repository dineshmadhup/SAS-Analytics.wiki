## Using Datalines Code:
### Reading data using @@

ODS HTML FILE = "/folders/myfolders/Module-7-sealife-datalines.html"; <br>
DATA marine; <br>
INPUT Name $ Family $ Length @@; <br>
DATALINES; <br>
beluga whale 15 dwarf shark 0.5 sperm whale 60 <br>
basking shark 30 humpback whale 50 whale shark 40 <br>
gray whale 50 blue whale 100 killer whale 30 <br>
mako shark 12 <br>  
; <br>
RUN; <br>
PROC PRINT DATA = marine; <br>
TITLE "Module-7-sealife-data-analysis"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>


## Using Infile Code:
### Using @@ to read data

ODS HTML FILE = "/folders/myfoldersModule-7-sealife-infile.html"; <br>
DATA marine; <br>
INFILE "/folders/myfolders/Sealife.txt"; <br>
INPUT Name $ Family $ Length @@; <br>
RUN; <br>
PROC PRINT DATA = marine; <br>
TITLE "Module-7-sealife-data-analysis"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>

## Output:

<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-7-sealife-data-analysis</td>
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
<td class="r data">15.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">dwarf</td>
<td class="l data">shark</td>
<td class="r data">0.5</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">sperm</td>
<td class="l data">whale</td>
<td class="r data">60.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">basking</td>
<td class="l data">shark</td>
<td class="r data">30.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">humpback</td>
<td class="l data">whale</td>
<td class="r data">50.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">whale</td>
<td class="l data">shark</td>
<td class="r data">40.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">7</th>
<td class="l data">gray</td>
<td class="l data">whale</td>
<td class="r data">50.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">8</th>
<td class="l data">blue</td>
<td class="l data">whale</td>
<td class="r data">100.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">9</th>
<td class="l data">killer</td>
<td class="l data">whale</td>
<td class="r data">30.0</td>
</tr>
<tr>
<th class="r rowheader" scope="row">10</th>
<td class="l data">mako</td>
<td class="l data">shark</td>
<td class="r data">12.0</td>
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