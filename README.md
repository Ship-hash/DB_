-- Create Employee Table
CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    department VARCHAR(50)
);

-- Create Salary Table
CREATE TABLE Salary (
    emp_id INT,
    total_salary DECIMAL(10,2),
    financial_year VARCHAR(10),
    FOREIGN KEY (emp_id) REFERENCES Employee(emp_id)
);

-- Create Performance Table
CREATE TABLE Performance (
    emp_id INT,
    rating INT CHECK (rating BETWEEN 1 AND 10),
    tag VARCHAR(20),
    FOREIGN KEY (emp_id) REFERENCES Employee(emp_id)
);

-- Insert 10 Records into Employee
INSERT INTO Employee VALUES
(101, 'Amit', 'IT'),
(102, 'Priya', 'HR'),
(103, 'Rahul', 'Finance'),
(104, 'Sneha', 'Marketing'),
(105, 'Karan', 'IT'),
(106, 'Neha', 'Sales'),
(107, 'Arjun', 'Finance'),
(108, 'Pooja', 'HR'),
(109, 'Rohan', 'IT'),
(110, 'Anjali', 'Marketing');

-- Insert 10 Records into Salary
INSERT INTO Salary VALUES
(101, 850000, '2025-26'),
(102, 650000, '2025-26'),
(103, 920000, '2025-26'),
(104, 700000, '2025-26'),
(105, 1200000, '2025-26'),
(106, 600000, '2025-26'),
(107, 980000, '2025-26'),
(108, 750000, '2025-26'),
(109, 1100000, '2025-26'),
(110, 680000, '2025-26');

-- Insert 10 Records into Performance
INSERT INTO Performance VALUES
(101, 8, 'Good'),
(102, 5, 'Avg'),
(103, 9, 'Excellent'),
(104, 4, 'Bad'),
(105, 10, 'Excellent'),
(106, 6, 'Avg'),
(107, 8, 'Good'),
(108, 7, 'Good'),
(109, 9, 'Excellent'),
(110, 3, 'Bad');

----------------------------------------------------
-- 1. Merge Employee + Salary
----------------------------------------------------
SELECT e.emp_id,
       e.emp_name,
       e.department,
       s.total_salary,
       s.financial_year
FROM Employee e
INNER JOIN Salary s
ON e.emp_id = s.emp_id;

----------------------------------------------------
-- 2. Merge Employee + Performance
----------------------------------------------------
SELECT e.emp_id,
       e.emp_name,
       e.department,
       p.rating,
       p.tag
FROM Employee e
INNER JOIN Performance p
ON e.emp_id = p.emp_id;

----------------------------------------------------
-- 3. Merge All Three Tables
----------------------------------------------------
SELECT e.emp_id,
       e.emp_name,
       e.department,
       s.total_salary,
       s.financial_year,
       p.rating,
       p.tag
FROM Employee e
INNER JOIN Salary s
ON e.emp_id = s.emp_id
INNER JOIN Performance p
ON e.emp_id = p.emp_id;

----------------------------------------------------
-- 4. Employees with Good or Excellent Performance
----------------------------------------------------
SELECT e.emp_id,
       e.emp_name,
       e.department,
       p.rating,
       p.tag
FROM Employee e
INNER JOIN Performance p
ON e.emp_id = p.emp_id
WHERE p.tag IN ('Good', 'Excellent');

----------------------------------------------------
-- 5. Top 5 Employees with Highest Salary
----------------------------------------------------
SELECT TOP 5
       e.emp_id,
       e.emp_name,
       e.department,
       s.total_salary,
       p.rating,
       p.tag
FROM Employee e
INNER JOIN Salary s
ON e.emp_id = s.emp_id
INNER JOIN Performance p
ON e.emp_id = p.emp_id
WHERE p.tag IN ('Good', 'Excellent')
ORDER BY s.total_salary DESC;
