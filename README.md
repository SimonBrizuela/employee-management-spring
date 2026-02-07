# Employee Management System - Spring Boot

A comprehensive RESTful API for employee management built with Spring Boot, Spring Security, JWT authentication, and MySQL. Features include role-based access control, employee CRUD operations, department management, and advanced search capabilities.

## Features

- JWT-based authentication and authorization
- Role-based access control (Admin, Manager, Employee)
- Complete employee management (CRUD)
- Department management
- Advanced search and filtering
- Pagination and sorting
- Input validation
- Exception handling
- MySQL database with JPA/Hibernate
- API documentation with Swagger/OpenAPI
- Spring Security configuration
- Audit logging

## Tech Stack

- **Framework**: Spring Boot 3.x
- **Security**: Spring Security with JWT
- **Database**: MySQL with JPA/Hibernate
- **Build Tool**: Maven
- **Documentation**: SpringDoc OpenAPI (Swagger)
- **Validation**: Bean Validation (JSR-380)

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- MySQL 8.0+

## Installation

```bash
# Clone the repository
git clone https://github.com/simonbrizuela/employee-management-spring.git
cd employee-management-spring

# Configure database
# Edit src/main/resources/application.properties

# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

## Configuration

Edit `src/main/resources/application.properties`:

```properties
# Server Configuration
server.port=8080

# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/employee_management
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# JWT Configuration
jwt.secret=your_secret_key_change_in_production
jwt.expiration=86400000

# Logging
logging.level.com.simonbrizuela=DEBUG
```

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/refresh` - Refresh JWT token

### Employees

- `GET /api/employees` - Get all employees (paginated)
- `GET /api/employees/{id}` - Get employee by ID
- `POST /api/employees` - Create employee (Admin/Manager)
- `PUT /api/employees/{id}` - Update employee (Admin/Manager)
- `DELETE /api/employees/{id}` - Delete employee (Admin)
- `GET /api/employees/search` - Search employees
- `GET /api/employees/department/{deptId}` - Get employees by department

### Departments

- `GET /api/departments` - Get all departments
- `GET /api/departments/{id}` - Get department by ID
- `POST /api/departments` - Create department (Admin)
- `PUT /api/departments/{id}` - Update department (Admin)
- `DELETE /api/departments/{id}` - Delete department (Admin)

## Request Examples

### Register User

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john.doe",
    "email": "john@example.com",
    "password": "SecurePass123",
    "role": "EMPLOYEE"
  }'
```

### Create Employee

```bash
curl -X POST http://localhost:8080/api/employees \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@company.com",
    "phone": "+1234567890",
    "position": "Software Engineer",
    "departmentId": 1,
    "salary": 75000,
    "hireDate": "2024-01-15"
  }'
```

### Search Employees

```bash
curl "http://localhost:8080/api/employees/search?keyword=engineer&department=IT&page=0&size=10" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Project Structure

```
employee-management-spring/
├── src/main/java/com/simonbrizuela/employeemanagement/
│   ├── config/
│   │   ├── SecurityConfig.java
│   │   ├── SwaggerConfig.java
│   │   └── JwtConfig.java
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── EmployeeController.java
│   │   └── DepartmentController.java
│   ├── dto/
│   │   ├── LoginRequest.java
│   │   ├── RegisterRequest.java
│   │   ├── EmployeeDTO.java
│   │   └── DepartmentDTO.java
│   ├── entity/
│   │   ├── User.java
│   │   ├── Employee.java
│   │   ├── Department.java
│   │   └── Role.java
│   ├── repository/
│   │   ├── UserRepository.java
│   │   ├── EmployeeRepository.java
│   │   └── DepartmentRepository.java
│   ├── service/
│   │   ├── AuthService.java
│   │   ├── EmployeeService.java
│   │   └── DepartmentService.java
│   ├── security/
│   │   ├── JwtTokenProvider.java
│   │   ├── JwtAuthenticationFilter.java
│   │   └── UserDetailsServiceImpl.java
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── ResourceNotFoundException.java
│   │   └── UnauthorizedException.java
│   └── EmployeeManagementApplication.java
├── src/main/resources/
│   ├── application.properties
│   └── application-dev.properties
├── src/test/java/
│   └── com/simonbrizuela/employeemanagement/
│       ├── controller/
│       └── service/
├── pom.xml
└── README.md
```

## Database Schema

### Users Table
- id (PK)
- username (unique)
- email (unique)
- password (hashed)
- role (ADMIN, MANAGER, EMPLOYEE)
- enabled
- created_at

### Employees Table
- id (PK)
- first_name
- last_name
- email (unique)
- phone
- position
- department_id (FK)
- salary
- hire_date
- created_at
- updated_at

### Departments Table
- id (PK)
- name (unique)
- description
- manager_id (FK)
- created_at

## Security

- Password encryption with BCrypt
- JWT-based stateless authentication
- Role-based authorization
- CORS configuration
- SQL injection prevention with JPA
- Input validation and sanitization

## API Documentation

Access Swagger UI after starting the application:

```
http://localhost:8080/swagger-ui.html
```

## Running Tests

```bash
mvn test
```

## Building for Production

```bash
mvn clean package -DskipTests
java -jar target/employee-management-0.0.1-SNAPSHOT.jar
```

## License

MIT License

## Author

Simon Brizuela
- GitHub: [@simonbrizuela](https://github.com/simonbrizuela)
- Email: simonbrizuela08@gmail.com

## Contributing

Pull requests are welcome. For major changes, please open an issue first.
