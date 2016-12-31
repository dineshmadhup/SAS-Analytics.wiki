## Code:

ODS HTML FILE = "/folders/myfolders/htmlfiles/Module-11-DLM-DSD-MISSOVER.html";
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
PROC PRINT DATA=music;
TITLE "CS589_B_Week10_10447";
Footnote "Spring 2016";
RUN;
ODS HTML CLOSE;
     