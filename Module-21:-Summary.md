## Code:

     ODS HTML FILE = "/folders/myfolders/pre-final-week14.html";
     /* Reading Text File*/
     Data person;
     INFILE "/folders/myfolders/DataFiles/person.txt";
     INPUT Last_name $ First_name $ Gender $;
     RUN;
     PROC SORT DATA=person;
     BY Last_name;
     PROC PRINT DATA=person;
     TITLE "Summary of All Modules";
     TITLE2 "Person Data-Text file";
     RUN;

     /* Reading Excel File*/
     PROC IMPORT DATAFILE= "/folders/myfolders/DataFiles/relation.xlsx"
			     DBMS=xlsx OUT=relation REPLACE;
			     GETNAMES=yes;
     RUN;
     PROC SORT DATA=relation;
     BY Last_name;

     PROC PRINT DATA=relation;
     TITLE "Summary of All Modules";
     TITLE2 "Relation_Excel file";
     RUN;

     /* Creating and Reading sql File*/
     LIBNAME mylib "/folders/myfolders/DineshLibrary/mylib/";

     PROC SQL;
	     CREATE TABLE mylib.table_1
	     (
		     Last_name	     char(11),
		     First_name	     char(11),
		     Id		     num	
	     );
	     INSERT INTO mylib.table_1
		     VALUES("Free", "Peter", 101)
		     VALUES("Huang", "Kim", 102)
		     VALUES("Osaka", "Sally", 103)
		     VALUES("Murad", "Lily", 104)
		     VALUES("Madhup", "Dinesh", 105);
		
	     CREATE TABLE mylib.table_2
	     (
		     Course			char(21),
		     Grade			char(2),
		     Id				num	
	     );
	
	     INSERT INTO mylib.table_2
		     VALUES("Java", "A+", 101)
		     VALUES("Database", "A", 105)
		     VALUES("Web Programming", "A+", 104)
		     VALUES("Embedded System", "A", 103)
		     VALUES("Project Management", "A", 102);


     *SELECT * from mylib.table_1;
     *SELECT * from mylib.table_2;

     /* Using SET to copy table_1 data to biography*/
     DATA biography;
     SET mylib.table_1;

     /* Sorting biography by id*/
     PROC SORT DATA=biography;
     BY Id;
     RUN;

     PROC PRINT DATA=biography;
     TITLE "Summary of All Modules";
     TITLE2 "TABLE 1_biography - Created by SQL";
     RUN;

     /* Using SET to copy table_2 data to coursetaken*/
     DATA coursetaken;
     SET mylib.table_2;

     /*Sorting coursetaken data*/
     PROC SORT DATA=coursetaken;
     BY Id;
     RUN;

     PROC PRINT DATA=coursetaken;
     TITLE "Summary of All Modules";
     TITLE2 "Course Taken";
     RUN;
     /*MERGE: biography and coursetaken*/
     DATA mergedata;
     MERGE biography coursetaken;
     BY Id;

     PROC PRINT DATA=mergedata;
     TITLE "Summary of All Modules";
     TITLE2 "Merge Data: biography and coursetaken";
     RUN;
     /*This is 1st approach to export xlsx file using proc export*/
     proc export data=mergedata
     outfile="/folders/myfolders/DataFiles/mergeData_week14.csv"
     dbms = CSV replace;
     RUN;

     /*This is 2nd approach to export xlsx file using HTML FILE*/
     /*
     ODS HTML FILE = "/folders/myfolders/htmlfiles/mergedata_week14.xlsx";
     ODS HTML CLOSE;
     */

     /*USING PROC FREQUENCY to count the grade*/
     PROC FREQ DATA = mergedata;
     TABLES Grade/NOCOL NOPERCENT NOROW;
     RUN;

     /*Using SET: biography and coursetaken*/

     DATA setdata;
     SET biography coursetaken;
     BY Id;
     PROC PRINT DATA=setdata;
     TITLE "Summary of All Modules";
     TITLE2 "Set Data: biography and coursetaken";
     RUN;

     proc export data=setdata
     outfile="/folders/myfolders/DataFiles/mergeData_week14.xlsx"
     dbms = xlsx replace;
     RUN;

     /*Using SET: relation, person, biography and coursetaken*/
     DATA setdata2;
     SET relation person setdata;

     PROC PRINT DATA=setdata2;
     TITLE "Summary of All Modules";
     TITLE2 "After set: relation and person and biography and coursetaken";
     RUN;
     ODS HTML CLOSE;

## Output:

<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">Person Data-Text file</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.PERSON">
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
<th class="l header" scope="col">Last_name</th>
<th class="l header" scope="col">First_name</th>
<th class="l header" scope="col">Gender</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="l data">M</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="l data">M</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">M</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">F</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">F</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX1"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">Relation_Excel file</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.RELATION">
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
<th class="l header" scope="col">dob</th>
<th class="l header" scope="col">FROM</th>
<th class="l header" scope="col">Relation</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="l data" nowrap>02-11-1978</td>
<td class="l data">USA</td>
<td class="l data">brother</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="l data" nowrap>03-10-1990</td>
<td class="l data">Canada</td>
<td class="l data">friend</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data" nowrap>05-20-1980</td>
<td class="l data">Nepal</td>
<td class="l data">me</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data" nowrap>08-11-1984</td>
<td class="l data">India</td>
<td class="l data">sister</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data" nowrap>06-22-1977</td>
<td class="l data">Japan</td>
<td class="l data">friend</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX2"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">TABLE 1_biography - Created by SQL</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.BIOGRAPHY">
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
<th class="l header" scope="col">Last_name</th>
<th class="l header" scope="col">First_name</th>
<th class="r header" scope="col">Id</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="r data">101</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="r data">102</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="r data">103</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="r data">104</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="r data">105</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX3"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">Course Taken</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.COURSETAKEN">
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
<th class="l header" scope="col">Course</th>
<th class="l header" scope="col">Grade</th>
<th class="r header" scope="col">Id</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Java</td>
<td class="l data">A+</td>
<td class="r data">101</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Project Management</td>
<td class="l data">A</td>
<td class="r data">102</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
<td class="r data">103</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Web Programming</td>
<td class="l data">A+</td>
<td class="r data">104</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Database</td>
<td class="l data">A</td>
<td class="r data">105</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX4"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">Merge Data: biography and coursetaken</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.MERGEDATA">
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
<th class="l header" scope="col">Last_name</th>
<th class="l header" scope="col">First_name</th>
<th class="r header" scope="col">Id</th>
<th class="l header" scope="col">Course</th>
<th class="l header" scope="col">Grade</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="r data">101</td>
<td class="l data">Java</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="r data">102</td>
<td class="l data">Project Management</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="r data">103</td>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="r data">104</td>
<td class="l data">Web Programming</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="r data">105</td>
<td class="l data">Database</td>
<td class="l data">A</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX5"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">Merge Data: biography and coursetaken</td>
</tr>
</table><br>
<div class="c proctitle">The FREQ Procedure</div>
<p>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Freq: One-Way Frequencies">
<colgroup>
<col>
</colgroup>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="l b header" scope="col">Grade</th>
<th class="r b header" scope="col">Frequency</th>
<th class="r b header" scope="col">Cumulative<br/> Frequency</th>
</tr>
</thead>
<tbody>
<tr>
<th class="l rowheader" scope="row">A</th>
<td class="r data">3</td>
<td class="r data">3</td>
</tr>
<tr>
<th class="l rowheader" scope="row">A+</th>
<td class="r data">2</td>
<td class="r data">5</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX6"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">Set Data: biography and coursetaken</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.SETDATA">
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
<th class="l header" scope="col">Last_name</th>
<th class="l header" scope="col">First_name</th>
<th class="r header" scope="col">Id</th>
<th class="l header" scope="col">Course</th>
<th class="l header" scope="col">Grade</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="r data">101</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">101</td>
<td class="l data">Java</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="r data">102</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">102</td>
<td class="l data">Project Management</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="r data">103</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">103</td>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">7</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="r data">104</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">8</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">104</td>
<td class="l data">Web Programming</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">9</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="r data">105</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">10</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">105</td>
<td class="l data">Database</td>
<td class="l data">A</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
<div class="branch">
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX7"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Summary of All Modules</td>
</tr>
<tr>
<td class="c systemtitle2">After set: relation and person and biography and coursetaken</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.SETDATA2">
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
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">last_name</th>
<th class="l header" scope="col">first_name</th>
<th class="l header" scope="col">dob</th>
<th class="l header" scope="col">FROM</th>
<th class="l header" scope="col">Relation</th>
<th class="l header" scope="col">Gender</th>
<th class="r header" scope="col">Id</th>
<th class="l header" scope="col">Course</th>
<th class="l header" scope="col">Grade</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="l data" nowrap>02-11-1978</td>
<td class="l data">USA</td>
<td class="l data">brother</td>
<td class="l data">&nbsp;</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="l data" nowrap>03-10-1990</td>
<td class="l data">Canada</td>
<td class="l data">friend</td>
<td class="l data">&nbsp;</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data" nowrap>05-20-1980</td>
<td class="l data">Nepal</td>
<td class="l data">me</td>
<td class="l data">&nbsp;</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data" nowrap>08-11-1984</td>
<td class="l data">India</td>
<td class="l data">sister</td>
<td class="l data">&nbsp;</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data" nowrap>06-22-1977</td>
<td class="l data">Japan</td>
<td class="l data">friend</td>
<td class="l data">&nbsp;</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">M</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">7</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">M</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">8</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">M</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">9</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">F</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">10</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">F</td>
<td class="r data">.</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">11</th>
<td class="l data">Free</td>
<td class="l data">Peter</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">101</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">12</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">101</td>
<td class="l data">Java</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">13</th>
<td class="l data">Huang</td>
<td class="l data">Kim</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">102</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">14</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">102</td>
<td class="l data">Project Management</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">15</th>
<td class="l data">Osaka</td>
<td class="l data">Sally</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">103</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">16</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">103</td>
<td class="l data">Embedded System</td>
<td class="l data">A</td>
</tr>
<tr>
<th class="r rowheader" scope="row">17</th>
<td class="l data">Murad</td>
<td class="l data">Lily</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">104</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">18</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">104</td>
<td class="l data">Web Programming</td>
<td class="l data">A+</td>
</tr>
<tr>
<th class="r rowheader" scope="row">19</th>
<td class="l data">Madhup</td>
<td class="l data">Dinesh</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">105</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">20</th>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="l data">&nbsp;</td>
<td class="r data">105</td>
<td class="l data">Database</td>
<td class="l data">A</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
</body>
</html>
