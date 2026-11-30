
# Enterprise Java Project – Student Management System

A Student Management System developed using **Java, Spring Boot, Spring Data JPA, and MySQL**. This project covers nine Enterprise Java laboratory experiments.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Spring Security
- JUnit and MockMvc
- cURL
- Git and GitHub
- IntelliJ IDEA

---

## Experiments

### Experiment 1: Introduction to Enterprise Java

**Objective:** Understand Enterprise Java fundamentals and enterprise application development.

**Concepts Covered:**
- Basic details about Enterprise Java 
- Introduction to Client-server architecture
- Backend development
- Enterprise application technologies

### Experiment 2: Project Setup and Environment Configuration

**Objective:** Create and configure a Spring Boot project in IntelliJ.

**Implementation:**
- Created a Spring Boot application.
- Configured Maven dependencies.
- Set up the project structure.
- Configured the application to run on port `8081`.

### Experiment 3: CRUD Operations Using REST APIs

**Objective:** Implement Create, Read, Update, and Delete operations.

**Implementation:**
- Created a Student model with ID, name, and email.
- Used `ArrayList` for temporary data storage.
- Implemented GET, POST, PUT, and DELETE APIs.

**Concepts Covered:**
- `@GetMapping`
- `@PostMapping`
- `@PutMapping`
- `@DeleteMapping`
- `@RequestBody`

### Experiment 4: MySQL Integration Using Spring Data JPA

**Objective:** Connect Spring Boot with MySQL for permanent data storage.

**Implementation:**
- Created the `studentdbej` database.
- Configured MySQL connectivity.
- Created the Student entity using `@Entity`.
- Created `StudentRepository` by extending `JpaRepository`.
- Implemented database CRUD operations.

**Important Methods:**
- `findAll()`
- `findById()`
- `save()`
- `deleteById()`

### Experiment 5: Derived Queries, Pagination, and Sorting

**Objective:** Retrieve student records efficiently.

**Implementation:**
- Implemented derived query methods.
- Used `Page`, `Pageable`, and `Sort`.
- Implemented search, pagination, and sorting APIs.

**Concepts Covered:**
- Derived query methods
- `Page`
- `Pageable`
- `Sort`

**Endpoints:**
- `GET /students/search/name/{name}`
- `GET /students/search/name/contains/{keyword}`
- `GET /students/search/email/{email}`
- `GET /students/page?page=0&size=2`
- `GET /students/sort/name`

### Experiment 6: One-to-Many Relationship Between Student and Course

**Objective:** Establish relationships between Student and Course entities.

**Implementation:**
- Created the Course entity.
- Used `@OneToMany` and `@ManyToOne`.
- Implemented cascading operations.
- Used `@JsonManagedReference` and `@JsonBackReference` to prevent infinite JSON recursion.
- Created an API to assign courses to students.

**Relationship:** One Student → Multiple Courses.

**Endpoints:**
- `POST /students/{studentId}/courses`
- `GET /courses`

### Experiment 7: Validation and Exception Handling

**Objective:** Validate incoming data and handle application errors.

**Implementation:**
- Used `@NotBlank`, `@Email`, and `@Positive`.
- Used `@Valid` for request validation.
- Implemented centralized exception handling using `@RestControllerAdvice`.
- Handled validation errors using `@ExceptionHandler`.

**Concepts Covered:**
- Bean Validation
- `@Valid`
- `@NotBlank`
- `@Email`
- `@Positive`
- `@RestControllerAdvice`
- `MethodArgumentNotValidException`

### Experiment 8: REST API Testing Using cURL, JUnit, and MockMvc

**Objective:** Test REST APIs and verify application functionality.

**Implementation:**
- Tested CRUD operations using cURL.
- Verified database records.
- Tested validation responses.
- Implemented automated testing using JUnit and MockMvc.

**Concepts Covered:**
- cURL commands
- JUnit testing
- MockMvc
- `@SpringBootTest`
- `@AutoConfigureMockMvc`
- HTTP status codes

**HTTP Status Codes:**

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 404 | Not Found |
| 500 | Internal Server Error |

### Experiment 9: Authentication Using Spring Security

**Objective:** Secure REST APIs using Spring Security.

**Implementation:**
- Added the Spring Security dependency.
- Configured authentication credentials.
- Implemented HTTP Basic Authentication.
- Configured public access to GET `/hello`.
- Protected other endpoints.

**Concepts Covered:**
- Spring Security
- Authentication
- HTTP Basic Authentication
- `SecurityFilterChain`
- `HttpSecurity`
- Security configuration

**Authentication:**
- Configured local demonstration credentials for testing.
- Protected endpoints require authentication.
- The `/hello` endpoint is publicly accessible.

*Local demonstration credentials are not included in this repository.*

---

## Project Structure


## Project Structure

```text
xyz/
│
├── .idea/
├── .mvn/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/xyz/
│   │   │       ├── config/
│   │   │       ├── controller/
│   │   │       ├── exception/
│   │   │       ├── repository/
│   │   │       ├── Course.java
│   │   │       ├── Student.java
│   │   │       └── XyzApplication.java
│   │   │
│   │   └── resources/
│   │
│   └── test/
│       └── java/
│           └── com/example/ucs067/xyz/
│               └── XyzApplicationTests.java
│
├── target/
│
├── .gitattributes
├── .gitignore
├── HELP.md
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```


---

## Database Configuration

This project uses MySQL as its database.

**Database Name:** `studentdbej`

Create the database in MySQL:

```sql
CREATE DATABASE studentdbej;
```

Configure `application.properties`:

```properties
spring.application.name=xyz
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdbej
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace `YOUR_PASSWORD` with your local MySQL password.


---

## How to Run the Project

1. Clone this repository:

```bash
git clone Enterprise-Java-Project.git
```

2. Open the project in IntelliJ IDEA or VS Code.
3. Make sure Java, Maven, and MySQL are installed.
4. Create the `studentdbej` database.
5. Configure MySQL credentials in `application.properties`.
6. Load Maven dependencies.
7. Run `XyzApplication.java`.

**Application URL:**

```text
http://localhost:8081
```

---

## REST API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get student by ID |
| POST | `/students` | Add a student |
| PUT | `/students/{id}` | Update student |
| DELETE | `/students/{id}` | Delete student |
| GET | `/students/search/name/{name}` | Search student by name |
| GET | `/students/search/name/contains/{keyword}` | Search by name keyword |
| GET | `/students/search/email/{email}` | Search student by email |
| GET | `/students/page` | Get paginated students |
| GET | `/students/sort/name` | Sort students by name |
| GET | `/courses` | Get all courses |
| POST | `/students/{studentId}/courses` | Assign course to student |
| GET | `/hello` | Public test endpoint |

---

## What I Learned

While completing these experiments, I got practical experience with Spring Boot and learned how a backend application communicates with a database through REST APIs and CRUD operations. I also worked with JPA relationships, data validation, API testing, and authentication.

---

## Author

**Name:** Neeshu Lochan  
**Course:** B.Tech – Computer Science and Engineering  
**Project:** Enterprise Java – Student Management System

---

