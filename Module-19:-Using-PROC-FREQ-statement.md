### Objective: How to use PROC FREQ statement using COFEE.TXT file to manipulate the data in SAS?

**Data File: Coffee.txt**

     esp w cap d cap w kon w ice w kon d esp d kon w ice d esp d
     cap w esp d cap d Kon d . d kon w esp d cap w ice w kon w
     kon w kon w ice d esp d kon w esp d esp w kon w cap w kon w

## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-19-PROC-FREQ-statement.html";
     DATA	orders;
	     INFILE "/folders/myfolders/DataFiles/Coffee.txt";
	     INPUT Coffee $ Window $ @@;
     RUN;
     PROC PRINT DATA=orders;
     TITLE "Module-19-PROC-FREQ-statement";
     TITLE2 "Coffee Data";
     FOOTNOTE "Spring 2016";

     PROC FREQ DATA=orders;
	     TABLES Window Window * Coffee/NOCOL NOPERCENT NOROW;

    RUN;
    ODS HTML CLOSE;

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-19-PROC-FREQ-statement</td>
</tr>
<tr>
<td class="c systemtitle2">Coffee Data</td>
</tr>
</table><br>
<div>
<div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Print: Data Set WORK.ORDERS">
<colgroup>
<col>
</colgroup>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th class="r header" scope="col">Obs</th>
<th class="l header" scope="col">Coffee</th>
<th class="l header" scope="col">Window</th>
</tr>
</thead>
<tbody>
<tr>
<th class="r rowheader" scope="row">1</th>
<td class="l data">esp</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">2</th>
<td class="l data">cap</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">3</th>
<td class="l data">cap</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">4</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">5</th>
<td class="l data">ice</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">6</th>
<td class="l data">kon</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">7</th>
<td class="l data">esp</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">8</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">9</th>
<td class="l data">ice</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">10</th>
<td class="l data">esp</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">11</th>
<td class="l data">cap</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">12</th>
<td class="l data">esp</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">13</th>
<td class="l data">cap</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">14</th>
<td class="l data">Kon</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">15</th>
<td class="l data">&nbsp;</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">16</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">17</th>
<td class="l data">esp</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">18</th>
<td class="l data">cap</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">19</th>
<td class="l data">ice</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">20</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">21</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">22</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">23</th>
<td class="l data">ice</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">24</th>
<td class="l data">esp</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">25</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">26</th>
<td class="l data">esp</td>
<td class="l data">d</td>
</tr>
<tr>
<th class="r rowheader" scope="row">27</th>
<td class="l data">esp</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">28</th>
<td class="l data">kon</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">29</th>
<td class="l data">cap</td>
<td class="l data">w</td>
</tr>
<tr>
<th class="r rowheader" scope="row">30</th>
<td class="l data">kon</td>
<td class="l data">w</td>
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
<td class="c systemtitle">Module-19-PROC-FREQ-statement</td>
</tr>
<tr>
<td class="c systemtitle2">Coffee Data</td>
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
<th class="l b header" scope="col">Window</th>
<th class="r b header" scope="col">Frequency</th>
<th class="r b header" scope="col">Cumulative<br/> Frequency</th>
</tr>
</thead>
<tbody>
<tr>
<th class="l rowheader" scope="row">d</th>
<td class="r data">13</td>
<td class="r data">13</td>
</tr>
<tr>
<th class="l rowheader" scope="row">w</th>
<td class="r data">17</td>
<td class="r data">30</td>
</tr>
</tbody>
</table>
</div>
</div>
<br>
<a name="IDX2"></a>
<div>
<div align="center">
<table  summary="Page Layout"><tr>
<td class="c t"><div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Freq: Cross-Tabular Freq Table">
<colgroup>
<col>
</colgroup>
<colgroup>
</colgroup>
<tbody>
<tr>
<th class="l t stacked_cell header" scope="col"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<th class="l t header top_stacked_value" scope="col">Frequency</th>
</tr>
</table></th>
</tr>
</tbody>
</table>
</div>
</td>
<td><div align="center">
<table class="table" cellspacing="0" cellpadding="5" rules="all" frame="box" bordercolor="#C1C1C1" summary="Procedure Freq: Cross-Tabular Freq Table">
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
<th class="c header" colspan="7" scope="colgroup">Table&nbsp;of&nbsp;Window&nbsp;by&nbsp;Coffee</th>
</tr>
<tr>
<th class="c b header" rowspan="2" scope="col">Window</th>
<th class="c b header" colspan="6" scope="colgroup">Coffee</th>
</tr>
<tr>
<th class="r header" scope="col">Kon</th>
<th class="r header" scope="col">cap</th>
<th class="r header" scope="col">esp</th>
<th class="r header" scope="col">ice</th>
<th class="r header" scope="col">kon</th>
<th class="r header" scope="col">Total</th>
</tr>
</thead>
<tbody>
<tr>
<th class="l t rowheader" scope="row">d       </th>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">1</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">2</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">6</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">2</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">1</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">12</td>
</tr>
</table></td>
</tr>
<tr>
<th class="l t rowheader" scope="row">w       </th>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">0</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">4</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">2</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">2</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">9</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">17</td>
</tr>
</table></td>
</tr>
<tr>
<th class="l t rowheader" scope="row">Total   </th>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">1</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">6</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">8</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">4</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">10</td>
</tr>
</table></td>
<td class="r t stacked_cell data"><table width="100%" border="0" cellpadding="5" cellspacing="0">
<tr>
<td class="r t data top_stacked_value">29</td>
</tr>
</table></td>
</tr>
<tr>
<th class="c header" colspan="7" scope="colgroup">Frequency&nbsp;Missing&nbsp;=&nbsp;1</th>
</tr>
</tbody>
</table>
</div>
</tr>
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