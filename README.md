# 🏦 Bank Statement Aggregator

The **Bank Statement Aggregator** is a Spring Boot-based system that allows users to register, log in, generate dummy bank statements, upload them to AWS S3, download and convert them into Java objects, and finally store them in a relational database.  
This project simulates a real-world use case of handling financial data aggregation across companies, branches, and users.

---

## 🚀 Features

- **User Authentication & Authorization**
  - Secure registration & login with Spring Security.
  - Password encryption.
  - Role-based access control.

- **Bank Statement Generation**
  - Dummy statements generated in CSV/JSON format.
  - Includes transactions like Transaction ID, Date, Amount, Description, Company.

- **AWS S3 Integration**
  - Upload generated statements to S3 bucket.
  - Create structured folders (`company_id/user_id/...`).
  - Download statements back from S3.

- **Database Management**
  - Store user, company, branch, and statement details.
  - Convert downloaded files into **Java objects** and persist them.
  - Proper entity relationships (Company → Users, Branches → Statements → Transactions).

- **User Dashboard**
  - View stored statements after processing.
  - Retrieve historical data.

---

## 📂 Project Structure

bank-statement-aggregator/
│── src/
│ └── main/
│ ├── java/com/example/aggregator/
│ │ ├── controllers/ # REST Controllers
│ │ ├── models/ # Entity classes (User, Company, Branch, Statement, Transaction)
│ │ ├── repositories/ # JPA Repositories
│ │ ├── services/ # Business logic (UserService, StatementService, AWSService)
│ │ └── utils/ # File & AWS helpers
│ └── resources/
│ └── application.properties
│── pom.xml
│── README.md


---

## 🗄 Database Schema

### Tables:
1. **Companies**
   - `company_id` (PK)  
   - `company_name`

2. **Users**
   - `user_id` (PK)  
   - `username`, `email`, `password`  
   - `company_id` (FK → Companies)

3. **Branches**
   - `branch_id` (PK)  
   - `branch_name`  
   - `company_id` (FK → Companies)

4. **BankStatements**
   - `statement_id` (PK)  
   - `user_id` (FK → Users)  
   - `company_id` (FK → Companies)  
   - `branch_id` (FK → Branches)  
   - `statement_date`  
   - `statement_data` (BLOB/Text)

5. **Transactions**
   - Stores parsed statement records as Java objects.

---

## ⚙️ Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Security, JPA/Hibernate  
- **Database:** MySQL / PostgreSQL  
- **Storage:** AWS S3  
- **Build Tool:** Maven  
- **Authentication:** JWT (JSON Web Token)  

---

## 🔑 Endpoints Overview

### User
- `POST /api/auth/register` → Register a new user  
- `POST /api/auth/login` → Login and get JWT token  

### Bank Statements
- `POST /api/statements/generate` → Generate and upload dummy statement to S3  
- `GET /api/statements/download/{userId}` → Download from S3 and process  
- `GET /api/statements/view/{userId}` → View stored statements from DB  

---

## ▶️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/bank-statement-aggregator.git
cd bank-statement-aggregator

2. Configure Database

Update your application.properties:
spring.datasource.url=jdbc:mysql://localhost:3306/bank_aggregator
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

3. Configure AWS S3
aws.s3.bucket-name=your-bucket-name
aws.s3.access-key=your-access-key
aws.s3.secret-key=your-secret-key
aws.s3.region=your-region

4. Build & Run
mvn clean install
mvn spring-boot:run

📊 Example Flow

1.User registers & logs in.

2.System generates a dummy CSV bank statement:

transaction_id,date,amount,description,company_name
TXN1001,2025-09-01,5000,Salary,Cognizant
TXN1002,2025-09-02,-200,ATM Withdrawal,Cognizant

3.File is uploaded to AWS S3 → companyId/userId/statement.csv

4.On request, the file is downloaded, parsed into Java objects, and stored in DB.

5.User retrieves statements from the DB via API.



