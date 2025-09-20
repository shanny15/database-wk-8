How to Run the Project
1. Prerequisites

MySQL installed on your system

MySQL client (Workbench, phpMyAdmin, or command-line interface)

2. Open MySQL

Launch your MySQL client.

3. Execute the SQL Script

Locate the library_db.sql file.

Run the script to create the database, tables, and insert sample data.

Using MySQL Workbench:

Open library_db.sql

Click Execute

Using Terminal / Command Line:

mysql -u your_username -p < library_db.sql

Replace your_username with your MySQL username. Enter your password when prompted.

4. Verify the Database
USE library_db;
SHOW TABLES;
SELECT * FROM Books;
SELECT * FROM Members;
