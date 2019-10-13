Welcome to the rest-api-backend-1 wiki!

	Instructions
	
	1. Clone repository
		$ git clone https://github.com/orlando-valencia/rest-api-backend-1.git
	2. Go to folder /rest-api-backend-1
		$ cd /rest-api-backend-1
	
	3. Run Spring boot
		$ mvn spring-boot:run
		
	4. Security
	Basically there are two types of users
	User 
		- can get all employees
		- can get one employee
		- can update an employee
		- can't activate/deactivate employees
		
		Login:
		user
		password
		
	ADMIN
		- can get all employees
		- can get one employee
		- can update an employee
		- can activate/deactivate employees
		
		Login:
		admin
		password
		
	5. Data base
	Database is H2 which is an internal database.
	Is accessible through http://localhost:8080/h2-console
	
	Access data:
		Saved Settings = Generic H2 (Embedded)
		Setting Name = Generic H2 (Embedded)
		DriverClass = org.h2.Driver
		JDBC URL = jdbc:h2:mem:db;DB_CLOSE_ON_EXIT=FALSE;DB_CLOSE_DELAY=-1;
		User Name = sa
		Password = 
	
	Database will have 3 rows by default
		Select * from employee;
		
	1	1985-05-25	2015-09-07	Test	Last	S	1
	2	1987-07-21	2015-09-10	Test2	Last2	Y	0
	3	1989-09-11	2016-10-10	Test3	Last3	Z	0
	
	6. REST Operations
	To call rest operations need to open Kenzan Rest Collection .postman_collection.json with Postman.
	Need to set basic auth in type of authentication and set the user that we want.
		
    - Get employees by an ID
	GET http://localhost:8080/api/employees/2
	
    POST Create new employees
	http://localhost:8080/api/employees
	
	Body Raw Content
	{
		"firstName": "Test4",
		"middleInitial": "T",
		"lastName": "Last4",
		"dateOfBirth": "1987-10-15",
		"dateOfEmployment": "2014-07-04"
	}
	
    Update existing employees (Change some values from the employee)
	PUT http://localhost:8080/api/employees/2
	{
		"firstName": "Test2",
		"middleInitial": "Y",
		"lastName": "Last2",
		"dateOfBirth": "1987-07-21",
		"dateOfEmployment": "2015-09-10",
		"status": 1
	}
	
    Delete employees is handled by two different methods using POST and only ADMIN User has access to activate and deactivate
	PUT http://localhost:8080/api/employees/deactivate/1
	PUT http://localhost:8080/api/employees/activate/3
	
    Get all employees
	GET http://localhost:8080/api/employees
	