# Web-Application-Hacking-SQL-Injection


## Overview
This project focuses on the offensive security aspect of web applications and databases. The objective was to deploy a local, vulnerable web server environment and successfully exploit an input validation flaw to extract unauthorized data from the backend database using **SQL Injection (SQLi)**.

## Environment & Tools
* **Target Environment:** Windows 11 Enterprise hosting XAMPP (Apache Web Server & MySQL Database).
* **Vulnerable Application:** DVWA (Damn Vulnerable Web Application).
* **Attacker Machine:** Kali Linux.
* **Network:** Local NAT Network (`10.0.2.x`).
* **Vulnerability Exploited:** Error-based / Boolean SQL Injection.

## Execution Steps

### 1. Infrastructure Deployment (Target Setup)
Configured the Windows 11 machine to act as a web server by installing XAMPP. The DVWA source code was deployed into the `htdocs` directory. The configuration file (`config.inc.php`) was modified to establish a connection with the local MySQL database with root privileges. The application database was successfully initialized via the setup script.

### 2. Security Downgrade & Reconnaissance
Accessed the DVWA platform remotely from the Kali Linux attacker machine. To simulate a legacy or poorly sanitized application, the DVWA security level was intentionally downgraded to `Low`. Navigated to the SQL Injection module, which presented a standard input field for a "User ID".

### 3. Payload Delivery
The input field lacked proper sanitization, allowing direct interaction with the backend database query. The following malicious payload was injected:
`' OR '1'='1`

## Findings & Results
The payload successfully altered the logic of the backend SQL query. By injecting an absolute truth (`1=1`), the `WHERE` clause condition was bypassed. 
As a result, the database returned all existing records in the `users` table, exposing the First Name and Surname of every registered user in the system.

> **Proof of Exploitation:**
![SQL Injection Result](./sql_injection.png)

## 💡 Conclusion & Mitigation
This lab demonstrates the catastrophic impact of trusting user input without validation. An attacker could use this same technique to dump sensitive financial data, passwords, or even drop entire tables. 
**Defensive Recommendation:** To prevent this vulnerability, developers must strictly use **Prepared Statements (Parameterized Queries)** instead of directly concatenating user input into SQL strings.
