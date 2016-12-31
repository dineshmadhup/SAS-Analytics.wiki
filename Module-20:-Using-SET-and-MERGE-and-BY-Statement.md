### How to use SET and MERGE with different FORMAT sets of data in SAS?

## Code:

     ODS HTML FILE = "/folders/myfolders/htmlfiles/WEEK13_EXERCISE2.html";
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