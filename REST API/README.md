# Student Management REST API

A RESTful CRUD application built with **Spring Boot** for managing student records. Records are stored in memory using an `ArrayList`, so no database setup is required.

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F)
![Build](https://img.shields.io/badge/Build-Maven-C71A36)
![Tested with](https://img.shields.io/badge/Tested%20with-Postman-FF6C37)

> Assignment project, Department of Information and Communication Technology, Mawlana Bhashani Science and Technology University (MBSTU).

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Request and Response Examples](#request-and-response-examples)
- [Testing](#testing)
- [Limitations and Future Work](#limitations-and-future-work)
- [Author](#author)

---

## Features

- Full CRUD operations on student records (create, read, update, delete)
- Clean REST design with all endpoints under `/api/students`
- Explicit HTTP status codes through `ResponseEntity` (`201`, `200`, `204`, `404`)
- Lightweight in-memory storage, with no database needed
- Minimal structure: three Java classes make up the whole application

## Tech Stack

| Item | Used in this project |
|------|----------------------|
| Language | Java 21 |
| Framework | Spring Boot 4.2.0 with Spring Web |
| Build tool | Maven |
| Storage | `ArrayList` (in memory) |
| Testing tool | Postman |

## Project Structure

```text
studentmanagement
├── pom.xml                              # Maven dependencies
└── src
    ├── main
    │   ├── java/com/studentmanagement
    │   │   ├── StudentManagementApplication.java   # Main class that starts Spring Boot
    │   │   ├── controller
    │   │   │   └── StudentController.java          # REST controller with the 5 endpoints
    │   │   └── model
    │   │       └── Student.java                    # Student class with 5 fields
    │   └── resources
    │       └── application.properties
    └── test/java                         # Context-load test
```

## Getting Started

### Prerequisites

- JDK 21 or later
- Maven 3.9 or later (or use the Maven wrapper if included)
- Postman (or any HTTP client) for testing

### Run the application

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd studentmanagement

# 2. Build and run
mvn spring-boot:run
```

By default, Spring Boot starts on **http://localhost:8080**. The API is then available at `http://localhost:8080/api/students`.

## API Endpoints

Base path: `/api/students`

| Method | Endpoint | Description | Success | Not found |
|--------|----------|-------------|---------|-----------|
| `POST` | `/api/students` | Adds a new student from the JSON body | `201 Created` | n/a |
| `GET` | `/api/students` | Returns the list of all students | `200 OK` | n/a |
| `GET` | `/api/students/{id}` | Returns one student by ID | `200 OK` | `404` |
| `PUT` | `/api/students/{id}` | Replaces the data of an existing student | `200 OK` | `404` |
| `DELETE` | `/api/students/{id}` | Removes a student by ID | `204 No Content` | `404` |

## Request and Response Examples

### Student model

| Field | Type | Example |
|-------|------|---------|
| `id` | number | `101` |
| `name` | string | `"Rahim Ahmed"` |
| `email` | string | `"rahim@gmail.com"` |
| `department` | string | `"CSE"` |
| `semester` | string | `"5th"` |

### Create a student (`POST /api/students`)

Request body:

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

Response: `201 Created`

### Try it with curl

```bash
# Create
curl -X POST http://localhost:8080/api/students \
  -H "Content-Type: application/json" \
  -d '{"id":101,"name":"Rahim Ahmed","email":"rahim@gmail.com","department":"CSE","semester":"5th"}'

# List all
curl http://localhost:8080/api/students

# Get one
curl http://localhost:8080/api/students/101

# Update
curl -X PUT http://localhost:8080/api/students/101 \
  -H "Content-Type: application/json" \
  -d '{"id":101,"name":"Rahim Ahmed","email":"rahim@gmail.com","department":"CSE","semester":"6th"}'

# Delete
curl -X DELETE http://localhost:8080/api/students/101
```

## Testing

All five endpoints were tested with Postman in sequence:

| Step | Request | Result | Status |
|------|---------|--------|--------|
| 1 | `POST /api/students` | Student created | `201` |
| 2 | `GET /api/students` | Students listed | `200` |
| 3 | `GET /api/students/{id}` | Student fetched by ID | `200` |
| 4 | `PUT /api/students/{id}` | Student updated | `200` |
| 5 | `DELETE /api/students/{id}` | Student deleted; list is then empty | `204` |

## Limitations and Future Work

- Data is held in an `ArrayList`, so it is **lost when the application stops**.
- Planned improvements:
  - Input validation
  - Duplicate ID check
  - Persistent storage with MySQL through Spring Data JPA

## Author

**MD Shawon Ali**
Student ID: IT24051
Department of Information and Communication Technology
Mawlana Bhashani Science and Technology University, Santosh, Tangail-1902

Submitted to **Dr. Ziaur Rahman**, Professor, Department of ICT, MBSTU.
