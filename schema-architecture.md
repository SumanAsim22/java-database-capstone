# Application Architecture

This Spring Boot application follows a **three-tier architecture** pattern:

**1. Presentation Layer**
   - Thymeleaf templates render server-side dynamic HTML web pages for Admin and Doctor dashboards
   - REST APIs generate structured JSON responses for front-end modules such as Appointment and Patient dashboards
     
**2. Application Layer**
   - Controllers serve as entry points for routing requests from the clients (both MVC and REST) to backend services
   - A common service layer handles all business logic and validation for the application
   - The service layer delegates data requests to the repository layer which interacts with connected databases
     
**3. Data Layer**
   - MySQL is used for structured and relational data such as patient, doctor, appointment, and admin data
   - JPA entities are used with MySQL to map the data models to underlying database tables
   - MongoDB is utilized for unstructured and nested data such as prescriptions
   - Document models are created to enable flexible persistence with MongoDB

# Data Flow

1. User initiates a request  
   - Through Thymeleaf (AdminDashboard/DoctorDashboard) or  
   - Via RESTful clients (Appointment or Patient APIs)

2. The request is routed by Spring Boot  
   - MVC Controllers handle server-rendered views (.html via Thymeleaf)  
   - REST Controllers handle HTTP API requests and respond in JSON

3. The controller invokes the appropriate Service Layer method  
   - Business rules are applied (e.g., check availability, validate form input)

4. The Service Layer calls the Repository Layer  
   - Spring Data JPA Repositories (for MySQL)  
   - Spring Data MongoDB Repositories (for Prescriptions)

5. Repositories query or persist data  
   - MySQL stores relational data (patients, appointments)  
   - MongoDB handles flexible schema documents (prescriptions)

6. Data is bound to Java models  
   - JPA Entities for SQL data (`@Entity`)  
   - MongoDB Documents (`@Document`) for NoSQL collections  

7. Response is generated  
   - Thymeleaf templates receive models and render HTML  
   - REST endpoints return serialized JSON data to clients
