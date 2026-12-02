# SHB Bank Management System Portal

##Project Description
The SHB Bank Management System is an educational web application for managing basic banking operations. Customers can register, sign in, view their account balance and full transaction history, and perform deposits, withdrawals, and transfers. Administrators can search customers, open customer accounts, review account details and transactions, and activate or deactivate accounts.

The application is built with Java 17, Jakarta Servlets, JSP, JDBC, and MySQL. It runs on Apache Tomcat and uses a browser-based interface. Customer registration and administrator account creation each open one savings account. Transfers update both account balances and record both sides of the transaction in a database transaction.
Technologies Used
- Java 17
- HTML5
- CSS3
- Jakarta Servlets 6.0
- JSP
- JDBC
- MySQL
- MySQL Connector/J 9.4.0
- Maven
- Apache Tomcat 10.1 or newer
- Apache NetBeans IDE
- XAMPP MySQL service for local development
Features
- Customer registration, login, and logout
- Automatic savings account opening for each new customer
- Account number, account status, and current balance display
- Deposit, withdrawal, and SHB-to-SHB transfer operations
- Full transaction history for customer accounts
- Customer password change
- Session-based login with a 15-minute idle timeout
- Admin login and dashboard
- Search and view customer records
- Create a customer and open an account
- View account details and full account transaction history
- View all recorded transactions
- Activate or deactivate customer accounts
- Database transaction handling for money transfers
Project Architecture
The application uses a servlet-based web architecture:
- JSP views — Render the login, registration, customer dashboard, and admin pages.
- Controller — PortalServlet routes customer and administrator requests.
- DAO — BankDao runs prepared SQL queries and updates database records.
- Database utility — Db opens JDBC connections using the configured database URL and credentials.
- Database — MySQL stores administrators, customers, accounts, transactions, beneficiaries, and login logs.
Database Details
- Database name: advanced_bank_demo_db
- Database: MySQL
- Schema setup file: Database/advanced_bank_demo_db.sql
- Sample data file: Database/sample_data.sql
- Tables: admins, customers, accounts, transactions, beneficiaries, and login_logs
The schema includes primary keys, foreign keys, indexes, unique account numbers, and decimal fields for account balances and transaction amounts. Import the sample data script once after creating the schema.
Installation and Execution
1. Install JDK 17, Apache NetBeans with Maven support, and Apache Tomcat 10.1 or newer.
2. Start Apache and MySQL in the XAMPP Control Panel.
3. Open http://localhost/phpmyadmin and import Database/advanced_bank_demo_db.sql.
4. Import Database/sample_data.sql once to add the demo accounts and records.
5. Open the project folder containing pom.xml in NetBeans and wait for Maven dependencies to load.
6. Register Apache Tomcat in NetBeans if it is not already configured.
7. Reload the Maven project, then choose Clean and Build followed by Run.
8. Open the customer portal at http://localhost:8080/shb-bank-portal/app/login.
9. Open the admin portal at http://localhost:8080/shb-bank-portal/app/admin-login.
If NetBeans assigns a different context path, use the URL shown in the deployment output.
Database Setup
1. Start the MySQL service in XAMPP.
2. Open http://localhost/phpmyadmin.
3. Select Import and choose Database/advanced_bank_demo_db.sql from the project folder.
4. Click Go to create the database and tables.
5. Import Database/sample_data.sql once to load the sample records.
6. Confirm that the tables appear under advanced_bank_demo_db.
The default JDBC URL in src/main/java/com/shb/bank/util/Db.java is:
jdbc:mysql://localhost:3307/advanced_bank_demo_db?useSSL=false&serverTimezone=UTC
The default database username is root and the password is blank. Update the JDBC settings if your local MySQL port or credentials differ. If Tomcat reports No suitable driver found, reload the Maven project and run Clean and Build. Confirm that mysql-connector-j-9.4.0.jar is included under target/shb-bank-portal/WEB-INF/lib.
Demo Login Accounts
These accounts are added by Database/sample_data.sql:
- Admin: demo_admin / AdminDemo@12345
- Customer: aarav.demo@shb.test / CustomerOne@123
- Customer: meera.demo@shb.test / CustomerTwo@123
Screenshots
Add screenshots of the SHB login page, customer dashboard, and admin dashboard here.
Deployment
The application is packaged as a Maven WAR for deployment to Apache Tomcat. For a local run, deploy it through NetBeans or copy target/shb-bank-portal.war to Tomcat’s webapps directory. No public deployment URL is configured.
GitHub Repository
Add the URL of the SHB project repository here after publishing it.

##Author
Sssvardhan
