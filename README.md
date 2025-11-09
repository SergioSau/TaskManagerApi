# TaskManager API

TaskManager API is a backend service built with **Java 21** and **Spring
Boot 3**.\
It provides a clean REST API for managing tasks through CRUD
operations.\
This project is suitable for learning backend development, connecting
with mobile/web applications, or showcasing as part of a professional
portfolio.

------------------------------------------------------------------------

## 🚀 Technologies Used

-   Java 21
-   Spring Boot 3
-   Spring Web (REST)
-   Spring Data JPA
-   H2 In-Memory Database
-   Lombok
-   Maven
-   Swagger / OpenAPI

------------------------------------------------------------------------

## 🗂️ Project Structure

    src/main/java/com/example/taskmanager
    ├── TaskManagerApplication.java
    ├── controller
    │   └── TaskController.java
    ├── model
    │   └── Task.java
    ├── repository
    │   └── TaskRepository.java
    └── service
        └── TaskService.java

### Layer Responsibilities

-   **model** --- JPA entity classes\
-   **repository** --- Database access layer\
-   **service** --- Business logic\
-   **controller** --- REST endpoints\
-   **TaskManagerApplication** --- Main Spring Boot entry point

------------------------------------------------------------------------

## ✅ REST API Endpoints

### Base URL

    http://localhost:8080/tasks

### Available Endpoints

Method   Endpoint        Description
  -------- --------------- -------------------------
GET      `/tasks`        Get all tasks
GET      `/tasks/{id}`   Get a task by ID
POST     `/tasks`        Create a new task
PUT      `/tasks/{id}`   Update an existing task
DELETE   `/tasks/{id}`   Delete a task

### Example JSON (Task)

``` json
{
  "title": "Buy groceries",
  "description": "Milk, bread, eggs"
}
```

------------------------------------------------------------------------

## 🗄️ Database Configuration (H2)

This project uses **H2 Database in memory**, so no external installation
is required.

### ✅ Access the H2 Console

URL:

    http://localhost:8080/h2-console

Connection settings:

-   **Driver:** org.h2.Driver\
-   **JDBC URL:** jdbc:h2:mem:testdb\
-   **User:** sa\
-   **Password:** *(leave empty)*

------------------------------------------------------------------------

## ▶️ How to Run the Project

### ✅ Option 1 --- IntelliJ IDEA

1.  Import the project as a **Maven Project**

2.  Open:

        TaskManagerApplication.java

3.  Click **Run**

------------------------------------------------------------------------

### ✅ Option 2 --- Terminal

From the project root directory:

    mvn clean install
    mvn spring-boot:run

------------------------------------------------------------------------

## ✅ Requirements

-   JDK 21\
-   Maven 3.9+\
-   IntelliJ IDEA (recommended)

------------------------------------------------------------------------

## 📌 Future Improvements

-   Input validation (Bean Validation)
-   Centralized exception handling (ControllerAdvice)
-   User authentication & authorization
-   PostgreSQL / MySQL integration
-   Deployment to Render / Railway / AWS
-   Unit & integration tests

------------------------------------------------------------------------

## 👤 Author

**Sergio Saucedo**\
Software Engineer --- Backend & Android Developer\
GitHub: *https://github.com/SergioSau*
