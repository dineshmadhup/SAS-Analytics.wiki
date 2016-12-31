## Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-9-address-MISSOVER.html"; <br>
DATA hoomeaddress; <br>
INFILE "/folders/myfolders/Address.txt" MISSOVER; <br>
INPUT <br>
		Name $ 1-13 <br>
		Number 15-18 <br>
		Street $ 20-37; <br>
; <br>
RUN; <br>
PROC PRINT DATA = hoomeaddress; <br>
TITLE "Module-9-address-MISSOVER"; <br>
Footnote "Spring 2016"; <br>
RUN; <br>
ODS HTML CLOSE; <br>


