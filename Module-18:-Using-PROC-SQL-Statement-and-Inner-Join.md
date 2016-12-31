## Code:

     LIBNAME sports "/folders/myfolders/Dlibrary/sports/";
     PROC SQL;
	     CREATE TABLE sports.customer
	     (
		     CustomerNumber num, Name char(17),
		     Address Char(20)
	     );
	     INSERT INTO sports.customer
		     VALUES(101, "Murphy's Sports", "115 Main St.")
		     VALUES(102, "Sun N Ski", "2106 Newberry Ave.")
		     VALUES(103, "Sports Outfitters", "19 Cary Way")
		     VALUES(104, "Cramer & Johnson", "4106 Arlington Blvd.")
		     VALUES(105, "Sports Savers", "2708 Broadway");

	
	     create table sports.service (
		     ServiceNumber num, 
		     ManagerName char(17), 
		     Department char(20)
	     );
	     INSERT INTO sports.service
		     VALUES(101, "Peter", "Schedule Repai")
		     VALUES(102, "John", "Non Schedule Repair")
		     VALUES(203, "Kim", "Body Shop Repair")
		     VALUES(204, "Lily", "Engine Repair")
		     VALUES(205, "Mike", "Oil Change");
	
     TITLE "Module 18: Using PROC SQL Statement and Inner Join";		

     /* Inner Join*/
     SELECT customer.Name, service.Department
     FROM sports.customer
     INNER JOIN sports.service
     ON customer.CustomerNumber=service.ServiceNumber;

     SELECT * FROM sports.customer;
     SELECT * FROM sports.service;


## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module 18: Using PROC SQL Statement and Inner Join</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure SQL: Query Results">
<colgroup>
<col>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="l b header" scope="col">EmpName</th>
<th class="l b header" scope="col">Address</th>
<th class="l b header" scope="col">ManagerName</th>
<th class="l b header" scope="col">Department</th>
</tr>
</thead>
<tbody>
<tr>
<td class="l data">Murphy&#39;s Sports</td>
<td class="l data">115 Main St.</td>
<td class="l data">Peter</td>
<td class="l data">Technician</td>
</tr>
<tr>
<td class="l data">Sun N Ski</td>
<td class="l data">2106 Newberry Ave.</td>
<td class="l data">John</td>
<td class="l data">Body Repair</td>
</tr>
<tr>
<td class="l data">Sports Outfitters</td>
<td class="l data">19 Cary Way</td>
<td class="l data">Kim</td>
<td class="l data">Scheduled Service</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX1"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module 18: Using PROC SQL Statement and Inner Join</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure SQL: Query Results">
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="r b header" scope="col">CustomerNumber</th>
<th class="l b header" scope="col">EmpName</th>
<th class="l b header" scope="col">Address</th>
</tr>
</thead>
<tbody>
<tr>
<td class="r data">101</td>
<td class="l data">Murphy&#39;s Sports</td>
<td class="l data">115 Main St.</td>
</tr>
<tr>
<td class="r data">102</td>
<td class="l data">Sun N Ski</td>
<td class="l data">2106 Newberry Ave.</td>
</tr>
<tr>
<td class="r data">103</td>
<td class="l data">Sports Outfitters</td>
<td class="l data">19 Cary Way</td>
</tr>
<tr>
<td class="r data">104</td>
<td class="l data">Cramer &amp; Johnson</td>
<td class="l data">4106 Arlington Blvd.</td>
</tr>
<tr>
<td class="r data">105</td>
<td class="l data">Sports Savers</td>
<td class="l data">2708 Broadway</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<p style="page-break-after: always;"><br/></p><hr size="3"/>
<a name="IDX2"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module 18: Using PROC SQL Statement and Inner Join</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure SQL: Query Results">
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="r b header" scope="col">CustomerNumber</th>
<th class="l b header" scope="col">ManagerName</th>
<th class="l b header" scope="col">Department</th>
</tr>
</thead>
<tbody>
<tr>
<td class="r data">101</td>
<td class="l data">Peter</td>
<td class="l data">Technician</td>
</tr>
<tr>
<td class="r data">102</td>
<td class="l data">John</td>
<td class="l data">Body Repair</td>
</tr>
<tr>
<td class="r data">103</td>
<td class="l data">Kim</td>
<td class="l data">Scheduled Service</td>
</tr>
<tr>
<td class="r data">204</td>
<td class="l data">Lily</td>
<td class="l data">Non Scheduled Service</td>
</tr>
<tr>
<td class="r data">205</td>
<td class="l data">Mike</td>
<td class="l data">Vehicle Registration</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
</div>
</body>
</html>