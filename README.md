# College Management System (Spring Boot + MySQL)

A production-ready starter for a **College Management System** with a clean architecture:

- Java 17, Spring Boot 3
- Spring Web, Spring Data JPA (Hibernate)
- Spring Security (JWT skeleton)
- MySQL 8
- Flyway DB migrations
- OpenAPI/Swagger
- Docker support

## Quick Start

1) Configure DB in `src/main/resources/application.yml` (or use Docker below).
2) Run DB with Docker:
```bash
docker compose up -d db
```
3) Start app:
```bash
./mvnw spring-boot:run
```
4) Swagger UI: `http://localhost:8080/swagger-ui/index.html`

> Default dev user is created on first run (see `DevDataLoader`).

## Modules already scaffolded
- Auth (JWT skeleton, endpoints stubbed)
- Academics (Course, Subject, Semester, Section)
- People (User/Role, Student, Faculty)
- Enrollment
- Health & Actuator

## Next steps
- Implement JWT token generation in `JwtService` and authentication filter.
- Add controllers for Attendance, Assessments, Fees.
- Flesh out DTOs and validation annotations.
