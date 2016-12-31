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
	
TITLE "CS589_B_WEEK12_10447";		

/* Inner Join*/
SELECT customer.Name, service.Department
FROM sports.customer
INNER JOIN sports.service
ON customer.CustomerNumber=service.ServiceNumber;


SELECT * FROM sports.customer;
SELECT * FROM sports.service;


## Output: