## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-15-PROC-CONTENTS-Statement.html";
     DATA sportscars;
     INFILE "/folders/myfolders/DataFiles/UsedCars.txt";
     INPUT Model $ Year Make $ Seats Color $;
     IF Year < 1975
	    THEN Status = "Classic";
     IF Model = "Corvette" OR Model = "Camaro"
	    THEN Make = "Chevy";
     IF Model = "Miata"
	    THEN DO;
		   MAKE = "Mazda";
		   Seats = 2;
     END;
     RUN;
     PROC PRINT DATA=sportscars;
     PROC CONTENTS DATA = sportscars;
     TITLE "Module-15-PROC-CONTENTS-Statement";
     FOOTNOTE "Spring 2016";
     RUN;
     ODS HTML CLOSE;

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-15-PROC-CONTENTS-Statement</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.SPORTSCARS">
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
<th class="l header" scope="col">Model</th>
<th class="r header" scope="col">Year</th>
<th class="l header" scope="col">Make</th>
<th class="r header" scope="col">Seats</th>
<th class="l header" scope="col">Color</th>
<th class="l header" scope="col">Status</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Corvette</td>
<td class="r data">1955</td>
<td class="l data">Chevy</td>
<td class="r data">2</td>
<td class="l data">black</td>
<td class="l data">Classic</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">XJ6</td>
<td class="r data">1995</td>
<td class="l data">Jaguar</td>
<td class="r data">2</td>
<td class="l data">teal</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Mustang</td>
<td class="r data">1966</td>
<td class="l data">Ford</td>
<td class="r data">4</td>
<td class="l data">red</td>
<td class="l data">Classic</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Miata</td>
<td class="r data">2002</td>
<td class="l data">Mazda</td>
<td class="r data">2</td>
<td class="l data">silver</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">CRX</td>
<td class="r data">2001</td>
<td class="l data">Honda</td>
<td class="r data">2</td>
<td class="l data">black</td>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">Camaro</td>
<td class="r data">2000</td>
<td class="l data">Chevy</td>
<td class="r data">4</td>
<td class="l data">red</td>
<td class="l data">&nbsp;</td>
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
<a name="IDX1"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-15-PROC-CONTENTS-Statement</td>
</tr>
</table><br>
<div class="c proctitle">The CONTENTS Procedure</div>
<p>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Contents: Attributes">
<colgroup>
<col>
<col>
<col>
<col>
</colgroup>
<tbody>
<tr>
<th class="l rowheader" scope="row">Data Set Name</th>
<td class="l data">WORK.SPORTSCARS</td>
<th class="l rowheader" scope="row">Observations</th>
<td class="l data">6</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Member Type</th>
<td class="l data">DATA</td>
<th class="l rowheader" scope="row">Variables</th>
<td class="l data">6</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Engine</th>
<td class="l data">V9</td>
<th class="l rowheader" scope="row">Indexes</th>
<td class="l data">0</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Created</th>
<td class="l data">04/18/2016 00:55:14</td>
<th class="l rowheader" scope="row">Observation Length</th>
<td class="l data">48</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Last Modified</th>
<td class="l data">04/18/2016 00:55:14</td>
<th class="l rowheader" scope="row">Deleted Observations</th>
<td class="l data">0</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Protection</th>
<td class="l data">&nbsp;</td>
<th class="l rowheader" scope="row">Compressed</th>
<td class="l data">NO</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Data Set Type</th>
<td class="l data">&nbsp;</td>
<th class="l rowheader" scope="row">Sorted</th>
<td class="l data">NO</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Label</th>
<td class="l data">&nbsp;</td>
<th class="l rowheader" scope="row">&nbsp;</th>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Data Representation</th>
<td class="l data">SOLARIS_X86_64, LINUX_X86_64, ALPHA_TRU64, LINUX_IA64</td>
<th class="l rowheader" scope="row">&nbsp;</th>
<td class="l data">&nbsp;</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Encoding</th>
<td class="l data">utf-8  Unicode (UTF-8)</td>
<th class="l rowheader" scope="row">&nbsp;</th>
<td class="l data">&nbsp;</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<a name="IDX2"></a>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Contents: Engine/Host Information">
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="c b header" colspan="2" scope="colgroup">Engine/Host Dependent Information</th>
</tr>
</thead>
<tbody>
<tr>
<th class="l rowheader" scope="row">Data Set Page Size</th>
<td class="l data">65536</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Number of Data Set Pages</th>
<td class="l data">1</td>
</tr>
<tr>
<th class="l rowheader" scope="row">First Data Page</th>
<td class="l data">1</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Max Obs per Page</th>
<td class="l data">1360</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Obs in First Data Page</th>
<td class="l data">6</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Number of Data Set Repairs</th>
<td class="l data">0</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Filename</th>
<td class="l data">/tmp/SAS_work0D2300000819_localhost.localdomain/SAS_work559100000819_localhost.localdomain/sportscars.sas7bdat</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Release Created</th>
<td class="l data">9.0401M3</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Host Created</th>
<td class="l data">Linux</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Inode Number</th>
<td class="l data">141639</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Access Permission</th>
<td class="l data">rw-rw-r--</td>
</tr>
<tr>
<th class="l rowheader" scope="row">Owner Name</th>
<td class="l data">sasdemo</td>
</tr>
<tr>
<th class="l rowheader" scope="row">File Size</th>
<td class="l data">128KB</td>
</tr>
<tr>
<th class="l rowheader" scope="row">File Size (bytes)</th>
<td class="l data">131072</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<a name="IDX3"></a>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Contents: Variables">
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
<th class="c b header" colspan="4" scope="colgroup">Alphabetic List of Variables and Attributes</th>
</tr>
<tr>
<th class="r b header" scope="col">#</th>
<th class="l b header" scope="col">Variable</th>
<th class="l b header" scope="col">Type</th>
<th class="r b header" scope="col">Len</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">Color</td>
<td class="l data">Char</td>
<td class="r data">8</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Make</td>
<td class="l data">Char</td>
<td class="r data">8</td>
</tr>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Model</td>
<td class="l data">Char</td>
<td class="r data">8</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">Seats</td>
<td class="l data">Num</td>
<td class="r data">8</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">Status</td>
<td class="l data">Char</td>
<td class="r data">7</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Year</td>
<td class="l data">Num</td>
<td class="r data">8</td>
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