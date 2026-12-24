# Smart Hybrid EV Charging & Authentication System

Backend REST API built with Java and Spring Boot to handle EV user authentication, charging station status, and charging session logs. Deployed and tested on an AWS EC2 Linux instance with MySQL.

## Built With
* Java, Spring Boot, Spring Data JPA, Hibernate
* MySQL
* AWS EC2 (Linux)
* Maven, JUnit, Mockito, Postman

## What It Does
* **User Auth:** Handles user registration, login, and basic account validation.
* **Charging Sessions:** Tracks active charging sessions (start time, stop time, energy consumed, and total cost).
* **Station Availability:** Lists charging points and updates status when a session starts or ends.
* **Database Indexing:** Added indexes on session and transaction log tables in MySQL to keep history queries fast.
* **Layered Structure:** Organized into Controller, Service, Repository, Entity, DTO, and custom exception handlers inside the `backend` module.

## Main API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Create a new user account |
| `POST` | `/api/auth/login` | Log in and validate user credentials |
| `GET` | `/api/stations` | Get list of charging stations |
| `POST` | `/api/sessions/start` | Start a new charging session |
| `PUT` | `/api/sessions/{id}/stop` | End a session and calculate billing |
| `GET` | `/api/sessions/history/{userId}` | View past charging logs for a user |

## Running It Locally

1. Clone the repository and move into the backend directory:
```bash
git clone https://github.com
cd Smart-EV-Charging-System/backend

2. Update your MySQL username and password in src/main/resources/application.properties:
properties
spring.datasource.url=jdbc:mysql://localhost:3306/ev_charging_db
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

3. Run with Maven:
bash
mvn spring-boot:run

Contact
Subhash Lakki
GitHub: //github.com
Email: lakkisubhash21@gmail.com
