# SHB Banking Portal

A Java web mini project for **SHB (State Holder Bank)**. It uses Java 17, HTML5, CSS3, JSP, Jakarta Servlets 6.0, JDBC, MySQL, MySQL Connector/J 9.4.0 and Apache Tomcat 10.1 or newer. It is structured as a Maven web application and can be opened in Apache NetBeans. The pages follow the supplied SHB login reference with a purple palette and a responsive layout.

## Features

- Customer self-registration, login, logout and a 15-minute idle session timeout
- Account overview, balance, deposit, withdrawal, SHB-to-SHB transfer, and complete customer transaction history
- Password change and simple password storage for classroom demonstrations
- Admin login, customer search, customer/account opening, account activation/deactivation, and complete account transaction history
- Foreign keys, unique account numbers, indexes, login activity records, and atomic balance/transaction updates
- Prepared SQL statements, session ID renewal on customer login, and session CSRF tokens on forms

This is an educational mini project. Passwords are stored as readable text so they can be inspected in phpMyAdmin; use this only with local demo data. It does not integrate with real payment rails or represent a production banking system.

## Requirements

- JDK 17
- Apache Maven 3.9+
- MySQL Server 8.0+
- MySQL Connector/J 9.4.0 (included by Maven)
- Apache Tomcat 10.1 or newer
- Apache NetBeans IDE with Maven support
- XAMPP Control Panel for the local MySQL-compatible database service

## Setup

1. In XAMPP Control Panel, start **Apache** and **MySQL**, then open phpMyAdmin. Import `Database/advanced_bank_demo_db.sql` and confirm that the `advanced_bank_demo_db` schema was created. The schema collation works with MySQL and MariaDB.
   To populate every table with demo records, also import `Database/sample_data.sql` once. Demo logins are `demo_admin` / `AdminDemo@12345`, `aarav.demo@shb.test` / `CustomerOne@123`, and `meera.demo@shb.test` / `CustomerTwo@123`.
2. Check the server type shown in phpMyAdmin. XAMPP commonly bundles MariaDB under the **MySQL** service name. This project includes MySQL Connector/J 9.4.0 and is configured for MySQL Server 8.0+. If your XAMPP instance is MariaDB and the JDBC driver cannot connect, use MySQL Server 8.0+ for this project, or replace the driver and JDBC URL with MariaDB Connector/J and `jdbc:mariadb:`.
3. Set JDBC connection settings before starting Tomcat. The defaults are `jdbc:mysql://localhost:3307/advanced_bank_demo_db`, user `root`, and an empty password. The default port is set to 3307 to match your XAMPP setup; change it in `Db.java` if your XAMPP MySQL port is different. Override settings with `SHB_DB_URL`, `SHB_DB_USER`, and `SHB_DB_PASSWORD` if needed.
4. Open the project in NetBeans using **File → Open Project**, select this folder, and let Maven resolve dependencies. The `pom.xml` configures Java 17, Servlet 6.0 and Connector/J 9.4.0.
5. To build the deployable WAR from a terminal in the project directory:

   ```powershell
   mvn clean package
   ```

   If Tomcat reports `No suitable driver found`, reload the Maven project and run **Clean and Build**. Confirm `mysql-connector-j-9.4.0.jar` is packaged under `target/shb-bank-portal/WEB-INF/lib`.

6. If you did not import the demo data, you can create an admin account. Supply an admin username and a password of at least 12 characters using environment variables, then run the bootstrap helper with the Maven dependencies on its classpath:

   ```powershell
   mvn dependency:build-classpath "-Dmdep.outputFile=target/classpath.txt"
   $env:SHB_ADMIN_USER = "shbadmin"
   $env:SHB_ADMIN_PASSWORD = "Choose-a-long-unique-password"
   java -cp "target/classes;$(Get-Content target/classpath.txt)" com.shb.bank.util.AdminBootstrap
   ```

7. In NetBeans, register Apache Tomcat 10.1+ under **Tools → Servers** and deploy the project, or copy `target/shb-bank-portal.war` to Tomcat's `webapps` directory. Start Tomcat and open:

   - Customer portal: `http://localhost:8080/shb-bank-portal/app/login`
   - Admin portal: `http://localhost:8080/shb-bank-portal/app/admin-login`

## Notes

- New customer accounts start with a zero balance and an account number generated from the customer ID.
- Each registration opens one savings account. Admins can view a customer's account details and full transaction history; the admin dashboard lists all customers and all transactions.
- For a transfer, both account rows are locked and both balance changes and transaction entries commit together. Any failure rolls the transaction back.
- Passwords are stored in the `password` column as readable text to make this classroom demo easy to inspect. Do not reuse real passwords or deploy this version publicly.
- The schema includes `beneficiaries` for extension, but saved-recipient management is not part of this mini project's current pages.
- Keep database credentials outside source control. Use HTTPS and review the application with a security professional before adapting it for real financial use.
