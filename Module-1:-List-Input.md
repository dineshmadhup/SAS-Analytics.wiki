## Using Datalines

## Code:

`ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-1-EXERCISE-1.html";` <br>
`DATA uspresidents;` <br>
`INPUT President$ Party$ Number;` <br>
`DATALINES;` <br>
`Adams F2` <br>
`Lincoln R 16` <br>
`Grant R 18` <br>
`Kennedy D 35` <br>
`;` <br>
`RUN;` <br>
`PROC PRINT DATA = uspresidents;` <br>
`TITLE "CS589_B_WEEK5_10447";` <br>
`FOOTNOTE "Spring 2016";` <br>
`RUN;` <br>
`ODS HTML CLOSE;` <br>



### Output:

<html>
<head>
<meta name="Generator" content="SAS Software Version 9.4, see www.sas.com">
<meta http-equiv="Content-type" content="text/html; charset=utf-8">


<script language="javascript" type="text/javascript">
<!-- 
function startup(){

}
function shutdown(){

}

//-->
</script>

</head>
<body onload="startup()" onunload="shutdown()" class="body">

<script language="javascript" type="text/javascript">
<!-- 
var _info = navigator.userAgent
var _ie = (_info.indexOf("MSIE") > 0
          && _info.indexOf("Win") > 0
          && _info.indexOf("Windows 3.1") < 0);
var _ie64 = _info.indexOf("x64") > 0

//-->
</script>

<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">

</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.USPRESIDENTS">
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
<th class="l header" scope="col">President</th>
<th class="l header" scope="col">Party</th>
<th class="r header" scope="col">Number</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">Adams</td>
<td class="l data">F2</td>
<td class="r data">.</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">Grant</td>
<td class="l data">R</td>
<td class="r data">18</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">Kennedy</td>
<td class="l data">D</td>
<td class="r data">35</td>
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