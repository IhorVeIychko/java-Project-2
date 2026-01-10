# Project 2: First Rest API Spring Application

## Description
A fully functional REST API designed to manage a "Product" resource. The project follows best practices by separating concerns into API, Domain, Service, Repository, and Support layers.

## Technologies Used
* **Java 17+** 
* **Spring Boot**: Web, Data JPA, DevTools 
* **H2 Database**: In-memory database for testing and development 
* **Swagger/OpenAPI**: For API documentation and testing
* **Postman**: Used for testing HTTP methods 

## Project Architecture
* **API Layer**: Handles HTTP requests/responses using `ProductController`.
* **Service Layer**: Contains business logic in `ProductService`.
* **Domain Layer**: Defines the `Product` entity.
* **Repository Layer**: Manages database operations via `JpaRepository`.
* **Support Layer**: Includes `ProductMapper` for DTO conversion and global exception handling.

## API Endpoints (CRUD)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **POST** | `/api/v1/products` | Create a new product  |
| **GET** | `/api/v1/products` | Retrieve all products  |
| **GET** | `/api/v1/products/{id}` | Find a product by ID  |
| **PUT** | `/api/v1/products/{id}` | Update an existing product  |
| **DELETE** | `/api/v1/products/{id}` | Remove a product  |

## Exception Handling
The application features a custom exception handler (`ProductExceptionAdvisor`). If a product is not found, the API returns a structured `ErrorMessageResponse` with a **404 Not Found** status instead of a generic 500 error.

## Documentation
* **Swagger UI**: `http://localhost:8080/swagger-ui/index.html`
* **H2 Console**: `http://localhost:8080/console` (JDBC URL: `jdbc:h2:mem:testdb`) 
* 
