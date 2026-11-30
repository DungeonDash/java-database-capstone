# System Architecture

The application follows a **layered architecture** built with Spring Boot, supporting both MVC and REST-based communication.

- **Thymeleaf** is used for server-side rendering of the Admin and Doctor dashboards.
- **REST APIs** handle requests from all other modules.
- **Controllers** delegate requests to a common Service Layer, which contains business logic and communicates with the appropriate repositories.

### Database Architecture

The application uses two databases: 

- **MySQL:** Stores relational data, including patients, doctors, appointments, and administrators. It uses Spring Data JPA with entity models.
- **MongoDB:** Stores prescription data using document-based models.

### Data Flow and Control

1. **User Access:** User accesses the application through the Admin, Doctor, or other module dashboards.

2. **Request Routing:** The request is routed to the appropriate Thymeleaf or REST Controller.

3. **Controller Processing:** The Controller forwards the request to the Service Layer.

4. **Business Logic:** The Service Layer processes business logic and communicates with repositories.

5. **Data Access:** Repositories interact with MySQL or MongoDB databases.

6. **Data Mapping:** Data is mapped into JPA entities or MongoDB document models.

7. **Response Handling:** The response is returned as rendered HTML through Thymeleaf or JSON through REST APIs.