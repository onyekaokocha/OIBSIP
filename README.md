Installation and configuration of DVWA on a local server

I installed xampp and set it up. I Downloaded a zip file of dvwa from github, after which i extracted the files. I renamed the DVWA folder, which i copied and pasted on the htdocs folder.  After trobleshooting several error, i was able to get a login page for the user.

I set the security level to 'low' and processed to the sql injection module. 

I carried out the classic payload ' or '1'='1 and it exposed usernames of every registered user on the database.

<img width="492" height="507" alt="Screenshot 2026-12-29 040527" src="https://github.com/user-attachments/assets/61b9143e-e399-45c3-a6fa-85501e7c33e5" />

I carried out my second pay load "1' UNION SELECT null, @@version". This ended up revealing the version of the database the sever is running on

<img width="487" height="295" alt="image" src="https://github.com/user-attachments/assets/0cb9262e-a43b-4d99-9c82-b0f9eb4a2f29" />

This demonstrates how SQL comments can alter the interpretation of the remaining query
<img width="662" height="230" alt="image" src="https://github.com/user-attachments/assets/f05fc1b2-62d9-40a5-972a-b1dedbc53ae7" />

### SQL Injection Vulnerability Assessment

What is SQL Injection?
SQL Injection (SQLi) is a web application security vulnerability that occurs when an application accepts user input and combines it directly with an SQL query without properly separating data from SQL instructions.

An attacker can manipulate the database query through specially crafted input, potentially allowing unauthorized access to information stored in the database.

In DVWA, the SQL Injection module demonstrates how poorly handled user input can affect database queries.

Why Do the Payloads Work?
The payloads work because the vulnerable application does not properly separate user input from the SQL query.

**Method:** Tested different SQL injection payloads against the DVWA SQL Injection module and observed how the application responded to manipulated user input.

**Findings:** The vulnerability demonstrates how improper handling of user input can allow SQL query manipulation and potentially expose database records, including user identification numbers and names.

**Security Impact:** SQL Injection can compromise the confidentiality and integrity of database information and may allow unauthorized database operations.

**Recommended Solution:** Developers should implement parameterized queries and prepared statements to separate SQL commands from user input. Additional measures include input validation, restricted database privileges and secure error handling.

**Conclusion:** This practical demonstrated the importance of secure database query handling. Prepared statements are an effective defence against SQL Injection because they prevent user input from being interpreted as SQL instructions.
