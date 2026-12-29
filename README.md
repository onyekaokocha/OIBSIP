Installation and configuration of DVWA on a local server

I installed xampp and set it up. I Downloaded a zip file of dvwa from github, after which i extracted the files. I renamed the DVWA folder, which i copied and pasted on the htdocs folder.  After trobleshooting several error, i was able to get a login page for the user.

I set the security level to 'low' and processed to the sql injection module. 

I carried out the classic payload ' or '1'='1 and it exposed usernames of every registered user on the database.

<img width="492" height="507" alt="Screenshot 2026-12-29 040527" src="https://github.com/user-attachments/assets/61b9143e-e399-45c3-a6fa-85501e7c33e5" />

I carried out my second pay load "1' UNION SELECT null, @@version". This ended up revealing the versin of the database the sever is running on

<img width="487" height="295" alt="image" src="https://github.com/user-attachments/assets/0cb9262e-a43b-4d99-9c82-b0f9eb4a2f29" />
