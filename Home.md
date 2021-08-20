1. Write a SQL query to get the nth highest salary from the Employee table.
```
+----+--------+
| Id | Salary |
+----+--------+
| 1  | 100    |
| 2  | 200    |
| 3  | 300    |
+----+--------+
```

For example, given the above Employee table, the nth highest salary where n = 2 is 200. If there is no nth highest salary, then the query should return null.
```
+------------------------+
| getNthHighestSalary(2) |
+------------------------+
| 200                    |
+------------------------+
```
```
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
  RETURN (
      # Write your MySQL query statement below.
      Select 
      		distinct(t.Salary) as getNthHighestSalary
      		From (Select 
      				Salary,
      				dense_rank() over(order by Salary desc) as r
      			  From Employee) t
      Where r=N
  );
END
```

rank()排序相同时会重复，总数不变，即会出现1、1、3这样的排序结果；
 
dense_rank()排序相同时会重复，总数会减少，即会出现1、1、2这样的排序结果；

row_number()排序相同时不会重复，会根据顺序排序。


```
SELECT IF(500<1000, "YES", “NO"
```


2. Write an SQL query to find all numbers that appear at least three times consecutively.
Return the result table in any order.
The query result format is in the following example:
```
Logs table:
+----+-----+
| Id | Num |
+----+-----+
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 2   |
| 5  | 1   |
| 6  | 2   |
| 7  | 2   |
+----+-----+
```
```
Result table:
+-----------------+
| ConsecutiveNums |
+-----------------+
| 1               |
+-----------------+
1 is the only number that appears consecutively for at least three times.
```
```
select 
	distinct Num as ConsecutiveNums
	from (select 
			Num, 
			lag (Num, 1) over (order by id) as Num1, 
 			lag (Num, 2) over (order by id) as Num2
        	from Logs) as sub
	where Num = Num1 and Num1 = Num2
```

```
Select 
	distinct l1.Num as ConsecutiveNums
	From Logs l1 
	join Logs l2 
	join Logs l3
    On l1.Id=l2.Id+1 and l1.Id=l2.Id+2
```

3. The Employee table holds all employees including their managers. Every employee has an Id, and there is also a column for the manager Id.
```
+----+-------+--------+-----------+
| Id | Name  | Salary | ManagerId |
+----+-------+--------+-----------+
| 1  | Joe   | 70000  | 3         |
| 2  | Henry | 80000  | 4         |
| 3  | Sam   | 60000  | NULL      |
| 4  | Max   | 90000  | NULL      |
+----+-------+--------+-----------+
```
Given the Employee table, write a SQL query that finds out employees who earn more than their managers. For the above table, Joe is the only employee who earns more than his manager.
```
Select 
	distinct(e1.Name)
	From Employe e1 
	join Employe e2
	On e1.ManagerId=e2.Id and e1.Salary>e2.Salary
```

4.
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| Id           | int     |
| Name         | varchar |
| Salary       | int     |
| DepartmentId | int     |
+--------------+---------+
```
Id is the primary key for this table.
Each row contains the ID, name, salary, and department of one employee.
Table: Department
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| Id          | int     |
| Name        | varchar |
+-------------+---------+
```
ID is the primary key for this table.
Each row contains the ID and the name of one department.

A company's executives are interested in seeing who earns the most money in each of the company's departments. A high earner in a department is an employee who has a salary in the top three unique salaries for that department.
Write an SQL query to find the employees who are high earners in each of the departments.
Return the result table in any order.
Write your MySQL query statement below
```
select 
	t2.Name Department,
	t1.Name Employee,
	t1.Salary
    from
    	(select 
    		*,
    		dense_rank() over(partition by DepartmentId order by Salary desc) r1
     	from Employee)t1
	join Department t2
	on t1.DepartmentId=t2.Id
	where t1.r1<=3
	order by t2.Name,t1.r1 asc
```

5. A university uses 2 data tables, student and department, to store data about its students and the departments associated with each major.

Write a query to print the respective department name and number of students majoring in each department for all departments in the department table (even ones with no current students).
Sort your results by descending number of students; if two or more departments have the same number of students, then sort those departments alphabetically by department name.The student is described as follow:

```
| Column Name  | Type      |
|--------------|-----------|
| student_id   | Integer   |
| student_name | String    |
| gender       | Character |
| dept_id      | Integer   |
```
where student_id is the student's ID number, student_name is the student's name, gender is their gender, and dept_id is the department ID associated with their declared major.

And the department table is described as below:
```
| Column Name | Type    |
|-------------|---------|
| dept_id     | Integer |
| dept_name   | String  |
```
where dept_id is the department's ID number and dept_name is the department name.

```
select 
	t2.dept_name,
	case when t1.student_number is not null then t1.student_number
     	     when t1.student_number is null then 0 end as student_number
	from
		(select 
			dept_id,
			count(student_id) student_number
			from student 
			group by dept_id)t1
			right join department t2
			on t1.dept_id=t2.dept_id
			order by 
					case when t1.student_number is not null then t1.student_number
     					  when t1.student_number is null then 0 end desc,
     				t2.dept_name
```

6. find consecutive seat
Several friends at a cinema ticket office would like to reserve consecutive available seats.
Can you help to query all the consecutive available seats order by the seat_id using the following cinema table?
```
| seat_id | free |
|---------|------|
| 1       | 1    |
| 2       | 0    |
| 3       | 1    |
| 4       | 1    |
| 5       | 1    |
```
```
Select 
	distinct seat_id
	From cinema c1
	Join cinema c2
	On abs(c1.seat_id-c2.seat_id)=1
		And c1.free=1 and c2.free=1
	Order by c1.seat_id
```
7. Table point holds the x coordinate of some points on x-axis in a plane, which are all integers.
 
Write a query to find the shortest distance between two points in these points.
```
| x   |
|-----|
| -1  |
| 0   |
| 2   |
```
```
select 
	distinct(abs(x1-x2)) as shortest
	from
		(select 
			t1.x x1,
			t2.x x2 
			from point t1 
			join point t2
			on t1.x!=t2.x)t
	order by abs(x1-x2)
	limit 1
```

8.
Given a table tree, id is the identifier of the tree node and p_id is its parent node's id.
```
+----+------+
| id | p_id |
+----+------+
| 1  | null |
| 2  | 1    |
| 3  | 1    |
| 4  | 2    |
| 5  | 2    |
+----+------+
```
Each node in the tree can be one of three types:
Leaf: if the node is a leaf node.
Root: if the node is the root of the tree.
Inner: If the node is neither a leaf node nor a root node.
Node '1' is root node, because its parent node is NULL and it has child node '2' and '3'.
Node '2' is inner node, because it has parent node '1' and child node '4' and '5'.
Node '3', '4' and '5' is Leaf node, because they have parent node and they don't have child node.

```
select 
	id,
	case when p_id is null then "Root"
     	when id in (select p_id from tree) then "Inner"
     	else "Leaf" end as "Type"
	from tree
```

9. Table: Customer
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| customer_id | int     |
| product_key | int     |
+-------------+---------+
```
product_key is a foreign key to the Product table.

 
Table: Product
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_key | int     |
+-------------+---------+
```
product_key is the primary key column for this table.

 
Write an SQL query for a report that provides the customer ids from the Customer table that bought all the products in the Product table.
Return the result table in any order.
```
with t1 as 
		(select 
			customer_id,
			count(distinct(product_key)) cnt 
			from Customer 
            group by customer_id)

select 
	customer_id 
	from t1 
	where cnt=(select count(distinct(product_key)) 
                      from Product)

select 
	c.customer_id
	from Customer c 
	join Product p
	on c.product_key=p.product_key
	GROUP BY c.customer_id
	having count(distinct(c.product_key))=(select count(distinct(product_key)) from Product)
````

SQL Schema

10. Table: Project
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| project_id  | int     |
| employee_id | int     |
+-------------+---------+
```
(project_id, employee_id) is the primary key of this table.
employee_id is a foreign key to Employee table.
Write an SQL query that reports all the projects that have the most employees.
```
   select 
	project_id 
	from Project
	group by project_id
	having count(employee_id)=
                (select count(employee_id) 
                	from Project 
                    group by project_id 
                    order by count(employee_id) desc 
                    limit 1)
```

11. Table: Project
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| project_id  | int     |
| employee_id | int     |
+-------------+---------+
```
(project_id, employee_id) is the primary key of this table.
employee_id is a foreign key to Employee table.

Table: Employee
```
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| employee_id      | int     |
| name             | varchar |
| experience_years | int     |
+------------------+---------+
```
employee_id is the primary key of this table.

 Write an SQL query that reports the most experienced employees in each project. In case of a tie, report all employees with the maximum number of experience years.
```
select 
	t.project_id,
	t.employee_id
	from 
		(select 
			p.project_id,
			e.employee_id,
			e.experience_years, 
        	rank() over(partition by p.project_id order by e.experience_years desc) rank1
        	from Project p 
        	join Employee e
        	on p.employee_id=e.employee_id) t
	where t.rank1=1
	group by t.project_id,t.employee_id
```

12.
Table: Product
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
| unit_price   | int     |
+--------------+---------+
```
product_id is the primary key of this table.

Table: Sales
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| seller_id   | int     |
| product_id  | int     |
| buyer_id    | int     |
| sale_date   | date    |
| quantity    | int     |
| price       | int     |
+------ ------+---------+
```
This table has no primary key, it can have repeated rows.
product_id is a foreign key to Product table.

 
Write an SQL query that reports the best seller by total sales price, If there is a tie, report them all.
```
select 
	t.seller_id
	from
    	(select 
    		seller_id,
            sum(price),
            dense_rank() over(order by sum(price) desc ) rank1 
     	from Sales 
     	group by seller_id) t
	where t.rank1=1
```

Write your MySQL query statement below
```
select 
	project_id 
	from Project
	having count(employee_id)=
				(select 
					count(*) 
                    from Project
                    group by project_id 
                    order by count(*) desc 
                    limit1 )
```

14. Table: Product
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
| unit_price   | int     |
+--------------+---------+
```
product_id is the primary key of this table.

Table: Sales
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| seller_id   | int     |
| product_id  | int     |
| buyer_id    | int     |
| sale_date   | date    |
| quantity    | int     |
| price       | int     |
+------ ------+---------+
```
This table has no primary key, it can have repeated rows.
product_id is a foreign key to Product table.

 
15. Write an SQL query that reports the buyers who have bought S8 but not iPhone. Note that S8 and iPhone are products present in the Product table
```
select 
	distinct(a.buyer_id)
	from
    	(select 
    		s.buyer_id 
    		from Sales s 
            join Product p 
            on s.product_id=p.product_id
     		where p.product_name='S8') a
	left outer join 
    	(select 
    		s.buyer_id 
    		from Sales s 
            join Product p 
            on s.product_id=p.product_id 
      		where p.product_name='iPhone') b
	on a.buyer_id=b.buyer_id
	where b.buyer_id is null
```
时间 Not between 
时间 (“date”+interval 1 year
and dispatch_date >= ("2019-06-23" - INTERVAL 1 YEAR)
where available_from < ("2019-06-23" - INTERVAL 30 DAY)

15. Table: Books
```
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| book_id        | int     |
| name           | varchar |
| available_from | date    |
+----------------+---------+
```
book_id is the primary key of this table.

Table: Orders
```
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| order_id       | int     |
| book_id        | int     |
| quantity       | int     |
| dispatch_date  | date    |
+----------------+---------+
```
order_id is the primary key of this table.
book_id is a foreign key to the Books table.

 
Write an SQL query that reports the books that have sold less than 10 copies in the last year, excluding books that have been available for less than 1 month from today. Assume today is 2019-06-23.
```
select 
	distinct(book_id),
	name 
	from Books 
    where available_from < ("2019-06-23"  - interval 30 DAY)
    	and book_id not in (select 
    							distinct book_id 
    							from Orders 
                        		where dispatch_date >= ("2019-06-23" - interval 1 YEAR)
                        		group by book_id
                        	having sum(quantity)>=10
                        	)
```
16. 
Table: Events
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| business_id   | int     |
| event_type    | varchar |
| occurences    | int     | 
+---------------+---------+
```
(business_id, event_type) is the primary key of this table.
Each row in the table logs the info that an event of some type occurred at some business a number of times.

 
The average activity for a particular event_type is the average occurrences across all companies that have this event.
An active business is a business that has more than one event_type such that its occurrence is strictly greater than the average activity for that event.
Write an SQL query to find all active businesses.
```
with t1 
	as 
	(select 
		event_type,
		avg(occurrences) event_mean
        from Events
        group by event_type)

select 
	e.business_id 
	from Events e 
	join t1 
	on e.event_type=t1.event_type 
		and e.occurences>t1.event_mean
	group by business_id
	having count(e.business_id)>1
```
17. Table: Actions
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| user_id       | int     |
| post_id       | int     |
| action_date   | date    |
| action        | enum    |
| extra         | varchar |
+---------------+---------+
```
There is no primary key for this table, it may have duplicate rows.
The action column is an ENUM type of ('view', 'like', 'reaction', 'comment', 'report', 'share').
The extra column has optional information about the action such as a reason for report or a type of reaction. 
Table: Removals
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| post_id       | int     |
| remove_date   | date    | 
+---------------+---------+
```
post_id is the primary key of this table.
Each row in this table indicates that some post was removed as a result of being reported or as a result of an admin review.

Write an SQL query to find the average for daily percentage of posts that got removed after being reported as spam, rounded to 2 decimal places.
```
Select 
	round(avg(pct),2),
	(Select count(distinct(r.post_id))/count(distinct(a.post_id)) pct
 	From Actions a
	Left join Removals r
 	On a.post_id=r.post_id 
 	Where a.extra='spam'
 	Group by a.action_date)t
```

年月变化

Date_format(to_date(string,”yyyy-mm-dd”),%y-%m)
“Yyyy-mm-dd”对应的类型
Year as a numeric, 4-digit value

%Y  Year as a numeric, 4-digit value 
%y  Year as a numeric, 2-digit value 
%M  Month name in full (January to December) 
%m  Month name as a numeric value (00 to 12) 
%D  Day of the month as a numeric value, followed by suffix (1st, 2nd, 3rd, ...) 
%d  Day of the month as a numeric value (01 to 31) 

18. Table: Products
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| product_id    | int     |
| new_price     | int     |
| change_date   | date    |
+---------------+---------+
```
(product_id, change_date) is the primary key of this table.
Each row of this table indicates that the price of some product was changed to a new price at some date.
 
Write an SQL query to find the prices of all products on 2019-08-16. Assume the price of all products before any change is 10.

Write your MySQL query statement below
```
select 
	distinct(p.product_id) product_id,
    ifnull(t.new_price,10) price 
	from Products p
	left join 
	(select 
		* 
       	from Products 
       	where (product_id,change_date) in 
            	(select 
            		product_id,
            		max(change_date) change_date 
                    from  Products
                    where change_date<='2019-08-16'
                    group by product_id))t
       	on p.product_id=t.product_id
```

19. Table: Players

```
+-------------+-------+
| Column Name | Type  |
+-------------+-------+
| player_id   | int   |
| group_id    | int   |
+-------------+-------+
```
player_id is the primary key of this table.
Each row of this table indicates the group of each player.

Table: Matches
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| match_id      | int     |
| first_player  | int     |
| second_player | int     | 
| first_score   | int     |
| second_score  | int     |
+---------------+---------+
```
match_id is the primary key of this table.
Each row is a record of a match, first_player and second_player contain the player_id of each match.
first_score and second_score contain the number of points of the first_player and second_player respectively.
You may assume that, in each match, players belong to the same group.

The winner in each group is the player who scored the maximum total points within the group. In the case of a tie, the lowest player_id wins.
Write an SQL query to find the winner in each group.
```
select 
	a.group_id GROUP_ID,
	a.player PLAYER_ID
	from 
    	(select 
    		p2.group_id,
    		z.player,
    		z.sum_score, 
        	row_number() over(partition by p2.group_id order by z.sum_score desc, z.player asc) rank1
        	from (select 
        			p1.player,
        			sum(p1.score) sum_score
              	  	from
          				(select 
          					first_player as player,
          					first_score as score 
          					from Matches
              			union all 
              			select
              				second_player as player,
              				second_score as score 
              				from Matches) p1
         			group by p1.player)z
        	join Players p2
        	on p2.player_id = z.player) a
	where a.rank1=1
```
sum( ) over(partition by ) 累计

```
select 
	t.gender,
	t.day,
	sum(t.sum_score) over(partition by gender order by day) total
    from (select 
    		gender,
    		day,
    		sum(score_points) sum_score 
           	from Scores
           	group by gender,day
           	order by gender,day) t
	group by t.gender,t.day
```

Self_join
```
select 
	t1.gender,
	t1.day,
	sum(t2.score_points) total
	from Scores t1
	join Scores t2
	on t1.day>=t2.day and t1.gender=t2.gender
```

20.
Table: Transactions
```
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| id             | int     |
| country        | varchar |
| state          | enum    |
| amount         | int     |
| trans_date     | date    |
+----------------+---------+
```
id is the primary key of this table.
The table has information about incoming transactions.
The state column is an enum of type ["approved", "declined"].

Table: Chargebacks
```
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| trans_id       | int     |
| trans_date     | date    |
+----------------+---------+
```
Chargebacks contain basic information regarding incoming chargebacks from some transactions placed in the Transactions table.
trans_id is a foreign key to the id column of the Transactions table.
Each chargeback corresponds to a transaction made previously even if they were not approved.
 
Write an SQL query to find for each month and country: the number of approved transactions and their total amount, the number of chargebacks, and their total amount.
Note: In your query, given the month and country, ignore rows with all zeros.
The query result format is in the following example:
```
select month,
       country,
       sum(case when state='approved' then cnt else 0 end) as approved_count,
       sum(case when state='approved' then amt else 0 end) as approved_amount,
       sum(case when state='back' then cnt else 0 end) as chargeback_count,
       sum(case when state='back' then amt else 0 end) as chargeback_amount
       from 
       	((select 
       		left(c.trans_date,7) month,
       		t.country,
            'back' as state, 
            count(c.trans_id) as cnt,
            sum(t.amount) as amt
       		from Chargebacks c
       		left join Transactions t
       		on c.trans_id=t.id
       		group by left(c.trans_date,7), t.country,state)
		union all
      	(select 
      		left(trans_date,7) month,
           	country,
           	state,
           	count(id),
           	sum(amount)
        	from Transactions
        	where state='approved'
       		group by left(trans_date,7),country,state)) tmp
	group by month,country
```

union all
sum(case when ...)

21. Table: Failed
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| fail_date    | date    |
+--------------+---------+
```
The primary key for this table is fail_date.
The failed table contains the days of failed tasks.

Table: Succeeded
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| success_date | date    |
+--------------+---------+
```
The primary key for this table is success_date.
The succeeded table contains the days of succeeded tasks.

A system is running one task every day. Every task is independent of the previous tasks. The tasks can fail or succeed.
Write an SQL query to generate a report of period_state for each continuous interval of days in the period from 2019-01-01 to 2019-12-31.
period_state is 'failed' if tasks in this interval failed or 'succeeded' if tasks in this interval succeeded. Interval of days are retrieved as start_date and end_date.

```
select 
	z.state period_state,
    min(z.date_) as start_date,
    max(z.date_) as end_date
	from
		(select 
			t.date_,
       		t.state,
       		t.rk,
       		rank() over(order by t.date_)-t.rk as group_
			from
				(select 
					fail_date date_, 
					'failed' as state,
					rank()over(order by fail_date) rk
					from Failed
				union all 
				select 
					success_date date_,
					'succeeded' as state,
					rank()over(order by success_date) rk
					from Succeeded)t)z
	where year(z.date_)=2019
	group by z.state,z.group_
```

连续登陆几天
Group by 的重点
 rank() over(order by t.date_)-t.rk as group_

```
21. Table: Employees
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| employee_id   | int     |
| employee_name | varchar |
| manager_id    | int     |
+---------------+---------+
```
employee_id is the primary key for this table.
Each row of this table indicates that the employee with ID employee_id and name employee_name reports his work to his/her direct manager with manager_id
The head of the company is the employee with employee_id = 1.

 
Write an SQL query to find employee_id of all employees that directly or indirectly report their work to the head of the company.
The indirect relation between managers will not exceed 3 managers as the company is small.
Return result table in any order without duplicates.

```
select 
	distinct(e1.employee_id)
	from Employees e1
	join Employees e2
	on e1.manager_id=e2.employee_id
	join Employees e3
	on e2.manager_id=e3.employee_id
	where e3.manager_id=1 and e1.employee_id!=1
```
```
## 解法2
select 
	distinct(e1.employee_id)
	from Employees e1,
     	Employees e2,
     	Employees e3
	where e1.manager_id=e2.employee_id
      	and e2.manager_id=e3.employee_id
      	and e3.manager_id =1
      	and e1.employee_id !=1```
23 
Table: Students
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| student_id    | int     |
| student_name  | varchar |
+---------------+---------+
```
student_id is the primary key for this table.
Each row of this table contains the ID and the name of one student in the school.

 
Table: Subjects
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| subject_name | varchar |
+--------------+---------+
```
subject_name is the primary key for this table.
Each row of this table contains the name of one subject in the school.

 
Table: Examinations
```
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| student_id   | int     |
| subject_name | varchar |
+--------------+---------+
```
There is no primary key for this table. It may contain duplicates.
Each student from the Students table takes every course from Subjects table.
Each row of this table indicates that a student with ID student_id attended the exam of subject_name.

Write an SQL query to find the number of times each student attended each exam.
Order the result table by student_id and subject_name.
```
select 
	s.student_id,
	s.student_name,
	sub.subject_name,
	count(e.subject_name) attended_exams
	from Students s
    join Subjects sub
    left join Examinations e
    on s.student_id=e.student_id and e.subject_name=sub.subject_name
    group by s.student_id,s.student_name,sub.subject_name
    order by s.student_id,sub.subject_name
```
24.
Table: Customer
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| customer_id   | int     |
| name          | varchar |
| visited_on    | date    |
| amount        | int     |
+---------------+---------+
```
(customer_id, visited_on) is the primary key for this table.
This table contains data about customer transactions in a restaurant.
visited_on is the date on which the customer with ID (customer_id) have visited the restaurant.
amount is the total paid by a customer.

 
You are the restaurant owner and you want to analyze a possible expansion (there will be at least one customer every day).
Write an SQL query to compute moving average of how much customer paid in a 7 days window (current day + 6 days before) .
The query result format is in the following example:
Return result table ordered by visited_on.
average_amount should be rounded to 2 decimal places, all dates are in the format ('YYYY-MM-DD').

```
with tmp as 
	(select 
		t.visited_on,
		t.amt,
		sum(t.amt) over(order by visited_on) sum_amt
	from
	(select 
		visited_on,
       	sum(amount) amt
       	from Customer 
       	group by visited_on)t)
       
select 
	a.visited_on,
    ifnull(a.amount,a.sum_amt) amount,
    round(ifnull(a.amount/7,a.sum_amt/7),2) average_amount
    from (select 
    		t2.visited_on,
    		t2.sum_amt,
    		t2.sum_amt-lag(t1.sum_amt,1)over(order by t1.visited_on) amount
			left join tmp t2
			on datediff(t2.visited_on,t1.visited_on)=6)a
	where a.visited_on is not null

```
create a temp that sum and sum()over()
sum-lag(sum) 求差值
datediff(a1,a2)=6


```
(select 
	u.name results
	from Movie_Rating m
	join Users u
	on m.user_id =u.user_id
	where left(m.created_at,7)='2020-02'
	group by u.name
	order by count(distinct(m.movie_id)) desc,u.name asc
	limit 1)
union 
(select 
	m2.title 
	from Movies m2 
	join Movie_Rating m1
	on m2.movie_id=m1.movie_id
	where left(m1.created_at,7)='2020-02'
	group by m2.title
	order by avg(m1.rating) desc,m2.title asc
	limit 1)
```

25. Table: Visits
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| user_id       | int     |
| visit_date    | date    |
+---------------+---------+
```
(user_id, visit_date) is the primary key for this table.
Each row of this table indicates that user_id has visited the bank in visit_date.

 
Table: Transactions
```
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| user_id          | int     |
| transaction_date | date    |
| amount           | int     |
+------------------+---------+
```
There is no primary key for this table, it may contain duplicates.
Each row of this table indicates that user_id has done a transaction of amount in transaction_date.
It is guaranteed that the user has visited the bank in the transaction_date.(i.e The Visits table contains (user_id, transaction_date) in one row)

 
A bank wants to draw a chart of the number of transactions bank visitors did in one visit to the bank and the corresponding number of visitors who have done this number of transaction in one visit.
Write an SQL query to find how many users visited the bank and didn't do any transactions, how many visited the bank and did one transaction and so on.
The result table will contain two columns:
* transactions_count which is the number of transactions done in one visit.
* visits_count which is the corresponding number of users who did transactions_count in one visit to the bank.
transactions_count should take all values from 0 to max(transactions_count) done by one or more users.
Order the result table by transactions_count.
```
with a as (
    select 
    	t2.transactions_count,
    	count(t2.user_id) as cnt
        from 
            (select 
            	transaction_date,
            	user_id,
            	count(user_id) transactions_count 
             	from Transactions
             	group by transaction_date,user_id) t2
    	group by t2.transactions_count
    	order by t2.transactions_count),

t1 as (
	select 
		row_number() over() as rnk 
       	from Transactions union select 0),


t2 as (
	select 
		0 as transactions_count, 
       	count(t.user_id) as visits_count
       	from (select 
       			user_id,
       			visit_date
             	from Visits
             	where (user_id,visit_date) not in 
             		  (select 
             		  	user_id, 
             		  	transaction_date 
             		  	from Transactions)
            )t
       	),
            
t3 as (
	select * from t2 
	union all 
	(select * from a))

select 
	t1.rnk transactions_count,
	ifnull(t3.visits_count,0) visits_count 
	from t1
	left join t3 on 
	t1.rnk=t3.transactions_count
	where t1.rnk<=(select max(transactions_count) from t3)
	order by t1.rnk
```

26. Table: UserActivity
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| username      | varchar |
| activity      | varchar |
| startDate     | Date    |
| endDate       | Date    |
+---------------+---------+
```
This table does not contain primary key.
This table contain information about the activity performed of each user in a period of time.
A person with username performed a activity from startDate to endDate.


Write an SQL query to show the second most recent activity of each user.
If the user only has one activity, return that one. 
A user can't perform more than one activity at the same time. Return the result table in any order.
```
with t as 
	(select 
		username,
		activity,
		startDate,
		endDate, 
		row_number() over(partition by username order by endDate desc)rank1
	from UserActivity)

select 
	username USERNAME,
	activity ACTIVITY, 
	startDate STARTDATE,
	t.endDate ENDDATE
	from t
	group by username
	having max(rank1)=1
union all 
select
	 username,
	 activity,
	 startDate,
	 t.endDate
	from t
	where rank1=2
	group by username,activity
	having max(rank1)>1
```
27. Table: Stocks
```
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| stock_name    | varchar |
| operation     | enum    |
| operation_day | int     |
| price         | int     |
+---------------+---------+
```
(stock_name, operation_day) is the primary key for this table.
The operation column is an ENUM of type ('Sell', 'Buy')
Each row of this table indicates that the stock which has stock_name had an operation on the day operation_day with the price.
It is guaranteed that each 'Sell' operation for a stock has a corresponding 'Buy' operation in a previous day.

 
Write an SQL query to report the Capital gain/loss for each stock.
The capital gain/loss of a stock is total gain or loss after buying and selling the stock one or many times.
Return the result table in any order.
The query result format is in the following example:

Write your MySQL query statement below
```
with t as (
	select 
		stock_name,
       	operation_day,
       	operation,
       	price,
       	row_number() over(partition by stock_name, operation order by operation_day) rank1
	from Stocks)

select 
	t1.stock_name,
	sum(t2.price-t1.price) as capital_gain_loss
 	from (select * from t where operation= 'Buy') t1
 	join (select * from t where operation= 'Sell') t2
	on t1.stock_name=t2.stock_name 
   		and t1.rank1=t2.rank1
	group by t1.stock_name
```


28. Table Activities:
```
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| sell_date   | date    |
| product     | varchar |
+-------------+---------+
```
There is no primary key for this table, it may contains duplicates.
Each row of this table contains the product name and the date it was sold in a market.
 
Write an SQL query to find for each date, the number of distinct products sold and their names.
The sold-products names for each date should be sorted lexicographically. 
Return the result table ordered by sell_date.
```
select 
    sell_date,
    count(distinct(product)) num_sold,
    group_concat(distinct(product) order by product separator ',') products
	from Activities
	group by sell_date
```




