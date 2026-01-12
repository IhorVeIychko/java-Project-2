# Project 2: First Rest API Spring Application

## Description
A fully functional REST API designed to manage a "Product" resource. The project follows best practices by separating concerns into API, Domain, Service, Repository, and Support layers.

## Technologies Used
* **Java 17+** 
* **Spring Boot**: Web, Data JPA, DevTools 
* **H2 Database**: In-memory database for testing and development
* <img width="2162" height="1015" alt="Знімок екрана 2026-01-12 160903" src="https://github.com/user-attachments/assets/581e9227-8312-4bc9-a17e-2682c666c2e1" />

* **Swagger/OpenAPI**: For API documentation and testing
* <img width="2498" height="1396" alt="Знімок екрана 2026-01-12 160714" src="https://github.com/user-attachments/assets/b44b5173-1456-4389-bac9-7ae790e0e3c1" />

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

<img width="2478" height="1077" alt="Знімок екрана 2026-01-12 160516" src="https://github.com/user-attachments/assets/da697024-f935-4550-92b4-f2a8610832cb" />
<img width="2497" height="1204" alt="Знімок екрана 2026-01-12 160458" src="https://github.com/user-attachments/assets/dc3e5243-4818-4be7-954f-99cd480b2fb6" />
<img width="2465" height="1294" alt="Знімок екрана 2026-01-12 160544" src="https://github.com/user-attachments/assets/6828446f-5459-456f-98af-5877b1cbce4d" />
<img width="2529" height="1355" alt="Знімок екрана 2026-01-12 160530" src="https://github.com/user-attachments/assets/06b5a753-4b4e-4b2a-b51a-f0b3f83ee23d" />
<img width="2466" height="1345" alt="Знімок екрана 2026-01-12 160558" src="https://github.com/user-attachments/assets/5401e9ae-5feb-4a28-bea8-482c7dc6b9f5" />

## Exception Handling
The application features a custom exception handler (`ProductExceptionAdvisor`). If a product is not found, the API returns a structured `ErrorMessageResponse` with a **404 Not Found** status instead of a generic 500 error.

## Documentation
* **Swagger UI**: `http://localhost:8080/swagger-ui/index.html`
* **H2 Console**: `http://localhost:8080/console` (JDBC URL: `jdbc:h2:mem:testdb`) 
* 
