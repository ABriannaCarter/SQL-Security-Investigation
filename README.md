# SQL Security Investigation

## Project Overview
This hands-on cybersecurity project demonstrates my ability to use SQL to investigate suspicious login activity, analyze security events, and identify employees requiring security updates.

## Tools and Technologies
- SQL
- MariaDB
- Linux Terminal
- Google Cybersecurity Professional Certificate training
- GitHub

## Project Objectives
- Investigate failed login attempts after business hours.
- Retrieve login attempts on specific dates.
- Identify login attempts outside of Mexico.
- Locate employees requiring security updates.
- Apply SQL filters to support security investigations.

## SQL Queries and Findings

### 1. Failed Login Attempts After Business Hours
```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00'
AND success = FALSE;
```
Identified 19 failed login attempts after business hours for further investigation.

### 2. Login Attempts on Specific Dates
```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
OR login_date = '2022-05-08';
```
Retrieved login activity on two dates associated with a simulated security incident.

### 3. Login Attempts Outside of Mexico
```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```
Filtered login records to exclude attempts originating in Mexico.

### 4. Marketing Department Security Updates
```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
AND office LIKE 'East%';
```
Identified seven employees in the Marketing department located in the East building.

### 5. Finance and Sales Security Updates
```sql
SELECT *
FROM employees
WHERE department = 'Finance'
OR department = 'Sales';
```
Identified 71 employee records for computer updates.

### 6. Employees Outside of IT
```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```
Identified employees outside the IT department who required security updates.

## Skills Demonstrated
- SQL database querying
- Security incident investigation
- Authentication log analysis
- Data filtering and analysis
- Security monitoring
- Analytical problem-solving
- Technical documentation

## Conclusion
This project strengthened my practical cybersecurity and SQL skills. I gained hands-on experience investigating suspicious login activity and identifying records relevant to security operations.

This project was completed in a simulated cybersecurity training environment.

## Author
AbBrianna Carter

Aspiring Cybersecurity, Cloud Security, and AI Security Professional
