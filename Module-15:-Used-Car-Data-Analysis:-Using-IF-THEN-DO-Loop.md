## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-15-IF-THEN-DO-Loop.html";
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
     PROC PRINT DATA = sportscars;
     TITLE "Module-15-IF-THEN-DO-Loop";
     FOOTNOTE "Spring 2016";
     RUN;
     ODS HTML CLOSE;

## Output:

<html>
<div class="branch">
<a name="IDX"></a>
<table class="systitleandfootercontainer" width="100%" cellspacing="1" cellpadding="1" rules="none" frame="void" border="0" summary="Page Layout">
<tr>
<td class="c systemtitle">Module-15-IF-THEN-DO-Loop</td>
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
</body>
</html>
