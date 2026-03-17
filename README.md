#  SQL Injection & XSS Vulnerability Scanner

# Project Description
This project is a basic web vulnerability scanner developed using Python. It detects common security issues like SQL Injection and Cross-Site Scripting (XSS) by injecting test payloads into web application inputs and analyzing the server response.



# Objective
- To understand web application vulnerabilities  
- To implement basic security testing techniques  
- To detect SQL Injection and XSS vulnerabilities  

---

# Tools & Technologies Used
- Python  
- Requests Library  
- Command Prompt  
- Test Website (http://testphp.vulnweb.com)  


# How It Works

# SQL Injection Scanner
- Sends SQL payloads to the URL  
- Checks response for SQL error messages  
- Identifies possible database vulnerabilities  

# XSS Scanner
- Injects JavaScript payload into URL  
- Checks if script is reflected in response  
- Detects XSS vulnerability  


# How to Run

1. Clone or download this repository  
2. Open Command Prompt in project folder  
3. Run the scripts:

bash
python sql_scanner.py
python xss_scanner.py
