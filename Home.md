Welcome to the CS490-003-ICP wiki!

# ICP 1 - 
The point of this ICP was to use Cassandra to create and table and run a number of queries on it.

1. The first task was to "List the empno,ename,jobtitle,and hiredate of employee from the employee table."
This was accomplished by first creating a table with 3 entries, and the required data field. Then running a select query for the information.
Results - 
* 1, 'Walter', '2018-06-04', 'HR'
* 2, 'Pranoop', '2018-02-14', 'Clerk'
* 3, 'Nate', '1980-12-17', 'Clerk'
2. List the name,salary of the employees who are clerks.
This was accomplished again with a simple query
Results-
* 'Pranoop', 1500
* 'Nate', 2000
3.List the name,job,salary of every employee joined on ‘december 17,1980’,
* 'Nate','Clerk', 2000
4. List name and annual salary of all the employees.
Results-
'Walter' 500
'Pranoop', 1500
'Nate', 2000
5. List the department name & deptno for departments having deptno.>=20
For this I first had to alter the table and update the entries to include the new fields
Results-
* 20, 'Sales'
6. Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.
Results-
* 'Walter', 500, 1
7.Write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N.
This one I was unable to get working.  Cassandra does not have built  in length funciton, so first it is necessary to create that.  Then you can run the select query.

# ICP 2 - 
The point of this ICP was to modify the wordCount function to instead count odds and evens
This was fairly simply, and involved using %2 on each value and then mapping these to either an odd or even key, then reducing all the odd/even keys together to get the final result

### input
I used a very simple input file 
1 2 3 4 5 6 7 8 9 10 
11 12 13 14 15 16 17 18 19 20 
21 22 23 24 25 26 27 28 29 30

### output
at the end the results were
even => 15
odd => 15

# ICP 7 - 

I was unable to get Solr working, centOS wouldn't load, so I could not work with Solr as I did not have access to linux.