# Hibernate maven setup

This repository demonstrates the setup of the **Hibernate framework** in Java and showcases how Hibernate communicates with a **MySQL database** in a **Maven-based project**.


- Hibernate ORM configuration with MySQL
- Maven-based dependency management
- Entity mapping using `.hbm.xml`
- Basic Hibernate operations setup (ready for CRUD)


Make sure you have the following installed:
- Java 8 or above
- MySQL Server
- Maven
- IDE (Eclipse/IntelliJ/VS Code)

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/hibernate-mysql-demo.git
2. Import the project as a Maven project in your IDE.
3. Configure your hibernate.cfg.xml with your database details:
   ```bash
   <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/yourdb</property>
   <property name="hibernate.connection.username">root</property>
   <property name="hibernate.connection.password">yourpassword</property>
5. Create the employee table in MySQL:
   ```bash
    CREATE TABLE employee (
       id INT PRIMARY KEY AUTO_INCREMENT,
       name VARCHAR(100)
   );
7. Run the Tester class to test the configuration.
 ```bash
#
 src/main/java
 └── com/hibernate/test
      ├── Employee.java
      └── Tester.java

src/main/resources
 ├── employee.hbm.xml
 └── hibernate.cfg.xml