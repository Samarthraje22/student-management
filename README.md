# Student Management System

A Spring Boot REST API for managing students and their enrolled courses, built with Spring Web MVC, Spring Data JPA (Hibernate), Spring Security (HTTP Basic Authentication), Bean Validation, and MySQL.

---

## Author & Academic Details

- **Name:** Samarthraje Sunil Kulat
- **Roll Number:** 12412006
- **Program:** B.Tech in Information Technology (5th Semester, 2026–2027)
- **Institution:** Indian Institute of Information Technology (IIIT), Sonepat
- **GitHub:** [https://github.com/Samarthraje22](https://github.com/Samarthraje22)

---

## Tech Stack

- **Language:** Java 21 (compatible with JDK 17+)
- **Framework:** Spring Boot 4.1.1
- **Web Layer:** Spring Web MVC (`spring-boot-starter-webmvc`)
- **Persistence:** Spring Data JPA / Hibernate (`spring-boot-starter-data-jpa`)
- **Validation:** Jakarta Bean Validation (`spring-boot-starter-validation`)
- **Security:** Spring Security with HTTP Basic Auth (`spring-boot-starter-security`)
- **Database:** MySQL 8.4 (`mysql-connector-j`)
- **Build Tool:** Apache Maven (with Maven Wrapper `./mvnw`)
- **Testing:** JUnit 5, Spring Boot Test, and `MockMvc` (`spring-boot-starter-webmvc-test`)

---

## Project Structure

All Java source files reside under the base package `com.example.uit067.studentmanagement`:

```text
src/
├── main/
│   ├── java/com/example/uit067/studentmanagement/
│   │   ├── StudentManagementApplication.java       # Spring Boot application entry point
│   │   ├── Student.java                          # JPA entity mapped to "students" table with validation
│   │   ├── Course.java                           # JPA entity linked to Student (@ManyToOne)
│   │   ├── config/
│   │   │   └── SecurityConfig.java               # HTTP Basic security filter chain configuration
│   │   ├── controller/
│   │   │   └── HelloController.java              # REST endpoints for students, courses, and /hello
│   │   ├── exception/
│   │   │   └── GlobalExceptionHandler.java       # @RestControllerAdvice for validation error responses
│   │   └── repository/
│   │       ├── StudentRepository.java            # JpaRepository<Student, Integer> + custom finders
│   │       └── CourseRepository.java             # JpaRepository<Course, Integer>
│   └── resources/
│       └── application.properties                # Server port, MySQL datasource, JPA, and security config
└── test/
    └── java/com/example/uit067/studentmanagement/
        └── StudentManagementApplicationTests.java # Integration & MockMvc endpoint/validation tests
```

---

## Setup & Configuration

### Prerequisites

- **JDK 17+** (Project configured for Java 21)
- **Maven** (or use the included `./mvnw` / `mvnw.cmd` wrapper)
- **MySQL 8.4** running locally on port `3306`

### 1. Database Setup

Create the MySQL database before starting the application:

```sql
CREATE DATABASE studentdb;
```

### 2. Application Properties

Configure `src/main/resources/application.properties` with your local MySQL credentials (replace `YOUR_MYSQL_PASSWORD` with your actual MySQL password or supply `SPRING_DATASOURCE_PASSWORD` as an environment variable):

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=admin123
```

### 3. Run the Application

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows (PowerShell / CMD)
.\mvnw.cmd spring-boot:run
```

The server starts on `http://localhost:8081`.

### 4. Run Automated Tests

```bash
# Linux / macOS
SPRING_DATASOURCE_PASSWORD=YOUR_MYSQL_PASSWORD ./mvnw test

# Windows (PowerShell)
$env:SPRING_DATASOURCE_PASSWORD="YOUR_MYSQL_PASSWORD"; .\mvnw.cmd test
```

The test suite (`StudentManagementApplicationTests`) verifies:
- `contextLoads()` — Spring application context startup
- `helloEndpointReturnsMessage()` — Public `GET /hello` response
- `invalidStudentDataReturnsBadRequest()` — Authenticated `POST /students` Bean Validation error payload (`400 Bad Request`)

---

## API Endpoints & Security Summary

`SecurityConfig` disables CSRF for stateless API usage, permits `GET /hello` publicly, and protects all other endpoints using HTTP Basic Authentication (`admin` / `admin123`).

### Core Endpoints

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/hello` | Public | Health/greeting check (`"Hello, Spring Boot!"`) |
| `GET` | `/students` | Authenticated | Retrieve all students |
| `GET` | `/students/{id}` | Authenticated | Retrieve a student by ID |
| `POST` | `/students` | Authenticated | Create a new student (validated with `@Valid`) |
| `PUT` | `/students/{id}` | Authenticated | Update an existing student by ID |
| `DELETE` | `/students/{id}` | Authenticated | Delete a student by ID |

### Additional Endpoints

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/student` | Authenticated | Returns a sample `Student` object |
| `GET` | `/students/page` | Authenticated | Paginated list of students (`Pageable`) |
| `GET` | `/students/sort/name` | Authenticated | Students sorted alphabetically by `name` |
| `GET` | `/students/search/name/{name}` | Authenticated | Find students by exact `name` |
| `GET` | `/students/search/name/contains/{keyword}` | Authenticated | Find students whose `name` contains `keyword` |
| `GET` | `/students/search/email/{email}` | Authenticated | Find students by exact `email` |
| `GET` | `/courses` | Authenticated | Retrieve all courses |
| `POST` | `/students/{studentId}/courses` | Authenticated | Enroll/assign a new course to a student |

---

## Sample `curl` Commands

### 1. Public Endpoint (No Auth Required)

```bash
curl -i http://localhost:8081/hello
```

### 2. Verify Protected Endpoint Rejects Unauthenticated Requests (`401 Unauthorized`)

```bash
curl -i http://localhost:8081/students
```

### 3. Create a Student (`POST /students`)

```bash
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul","email":"rahul@example.com"}'
```

### 4. Test Validation Errors (`400 Bad Request`)

```bash
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"","email":"not-an-email"}'
```

### 5. List All Students (`GET /students`)

```bash
curl -i -u admin:admin123 http://localhost:8081/students
```

### 6. Get a Student by ID (`GET /students/{id}`)

```bash
curl -i -u admin:admin123 http://localhost:8081/students/1
```

### 7. Update a Student (`PUT /students/{id}`)

```bash
curl -i -u admin:admin123 -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul Sharma","email":"rahul.sharma@example.com"}'
```

### 8. Delete a Student (`DELETE /students/{id}`)

```bash
curl -i -u admin:admin123 -X DELETE http://localhost:8081/students/1
```
