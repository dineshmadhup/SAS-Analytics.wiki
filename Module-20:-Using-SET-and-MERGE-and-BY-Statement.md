### How to use SET and MERGE with different FORMAT sets of data in SAS?

## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/Module 20-SET-MERGE-BY-Statement.html";
     LIBNAME mylib "/folders/myfolders/DineshLibrary/mylib/";

     PROC SQL;
	     CREATE TABLE mylib.biography
	     (
		     id	             num,
		     last_name	     char(11),
		     first_name	     char(11),
		     gender	     char(1),
		     major           char(5)		
	     );
	     INSERT INTO mylib.biography
		     VALUES(107, "Huang", "Peter", "M", "MSCS")
		     VALUES(101, "Frere", "Kim", "M", "MBA")
		     VALUES(109, "Osaka", "Sally", "F", "MSCSE")
		     VALUES(123, "Murad", "Lily", "F", "MSCS")
		     VALUES(188, "Madhup", "Dinesh", "M", "MBA");

     /*SELECT * from mylib.biography;*/

     DATA bio;
     SET mylib.biography;

     PROC SORT DATA=bio;
     BY last_name;
     RUN;

     PROC PRINT DATA=bio;
     TITLE "Using SET and MERGE and BY Statement";
     TITLE2 "Personal Biography";
     FOOTNOTE "Spring 2016";


     /* Importing Data from excel file */

     PROC IMPORT DATAFILE="/folders/myfolders/DataFiles/aboutDinesh.xlsx"
			     DBMS=xlsx OUT=coursegrade replace;
     RUN;

     PROC SORT DATA=coursegrade;
     BY last_name;

     PROC PRINT DATA=coursegrade;
     TITLE "Using SET and MERGE and BY Statement";
     TITLE2 "Course Letter Grade";
     FOOTNOTE "Spring 2016";
     RUN;

     DATA afterset;
     SET bio coursegrade;
     BY last_name;

     PROC PRINT DATA=afterset;
     TITLE "Using SET and MERGE and BY Statement";
     TITLE2 "After SET Result";
     FOOTNOTE "Spring 2016";

     proc export data=coursegrade
     outfile="/folders/myfolders/DataFiles/afterSetData_week13.xlsx"
     dbms = xlsx replace;

     DATA aftermerge;
     MERGE bio coursegrade;
     BY last_name;

     PROC PRINT DATA=aftermerge;
     TITLE "Using SET and MERGE and BY Statement";
     TITLE2 "After MERGE Result--Perdonal Biography and Course Grade";
     FOOTNOTE "Spring 2016";

     proc export data=coursegrade
     outfile="/folders/myfolders/DataFiles/afterMergeData_week13.xlsx"
     dbms = xlsx replace;

     ODS HTML CLOSE;

## Output:

<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX1"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Using SET and MERGE and BY Statement</td>
</tr>
<tr>
<td class="c systemtitle2">Course Letter Grade</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.COURSEGRADE">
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
<th class="l header" scope="col">last_name</th>
<th class="l header" scope="col">first_name</th>
<th class="l header" scope="col">course_number</th>
<th class="l header" scope="col">course</th>
<th class="l header" scope="col">grade</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Frere</td>
<td class="l data">Kim</td>
<td class="l data">CS456</td>
<td class="l data">Database</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Huang</td>
<td class="l data">Peter</td>
<td class="l data">CS480</td>
<td class="l data">Java</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">CS589</td>
<td class="l data">SAS</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">CS526</td>
<td class="l data">PHP</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">CS470</td>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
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
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX2"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Using SET and MERGE and BY Statement</td>
</tr>
<tr>
<td class="c systemtitle2">After SET Result</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.AFTERSET">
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
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="r header" scope="col">id</th>
<th class="l header" scope="col">last_name</th>
<th class="l header" scope="col">first_name</th>
<th class="l header" scope="col">gender</th>
<th class="l header" scope="col">major</th>
<th class="l header" scope="col">course_number</th>
<th class="l header" scope="col">course</th>
<th class="l header" scope="col">grade</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="r data">101</td>
<td class="l data">Frere</td>
<td class="l data">Kim</td>
<td class="l data">M</td>
<td class="l data">MBA</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="r data">.</td>
<td class="l data">Frere</td>
<td class="l data">Kim</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">CS456</td>
<td class="l data">Database</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="r data">107</td>
<td class="l data">Huang</td>
<td class="l data">Peter</td>
<td class="l data">M</td>
<td class="l data">MSCS</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="r data">.</td>
<td class="l data">Huang</td>
<td class="l data">Peter</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">CS480</td>
<td class="l data">Java</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="r data">188</td>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">M</td>
<td class="l data">MBA</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="r data">.</td>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">CS589</td>
<td class="l data">SAS</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">7</th>
<td class="r data">123</td>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">F</td>
<td class="l data">MSCS</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">8</th>
<td class="r data">.</td>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">CS526</td>
<td class="l data">PHP</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">9</th>
<td class="r data">109</td>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">F</td>
<td class="l data">MSCSE</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">10</th>
<td class="r data">.</td>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">CS470</td>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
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
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX3"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Using SET and MERGE and BY Statement</td>
</tr>
<tr>
<td class="c systemtitle2">After MERGE Result--Perdonal Biography and Course Grade</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.AFTERMERGE">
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
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="r header" scope="col">id</th>
<th class="l header" scope="col">last_name</th>
<th class="l header" scope="col">first_name</th>
<th class="l header" scope="col">gender</th>
<th class="l header" scope="col">major</th>
<th class="l header" scope="col">course_number</th>
<th class="l header" scope="col">course</th>
<th class="l header" scope="col">grade</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="r data">101</td>
<td class="l data">Frere</td>
<td class="l data">Kim</td>
<td class="l data">M</td>
<td class="l data">MBA</td>
<td class="l data">CS456</td>
<td class="l data">Database</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="r data">107</td>
<td class="l data">Huang</td>
<td class="l data">Peter</td>
<td class="l data">M</td>
<td class="l data">MSCS</td>
<td class="l data">CS480</td>
<td class="l data">Java</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="r data">188</td>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">M</td>
<td class="l data">MBA</td>
<td class="l data">CS589</td>
<td class="l data">SAS</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="r data">123</td>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">F</td>
<td class="l data">MSCS</td>
<td class="l data">CS526</td>
<td class="l data">PHP</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="r data">109</td>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">F</td>
<td class="l data">MSCSE</td>
<td class="l data">CS470</td>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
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
