# Employee CRUD Demo - Spring Boot Application (OpenAPI/Swagger Version)

## Overview
A comprehensive Spring Boot application demonstrating CRUD operations with **Spring Data JPA** and featuring **OpenAPI 3.0/Swagger** integration for automatic API documentation generation. This version includes interactive API documentation and testing capabilities.

## Project Structure

```
cruddemo/
├── entity/           # JPA Entity classes
├── persistence/      # Spring Data JPA Repository interfaces
├── service/         # Business service interfaces
├── service/impl/    # Service implementations
├── rest/            # REST Controller
├── application.properties
└── pom.xml
```

## Key Technologies

- **Spring Boot 4.0.2**: Application framework
- **Spring Data JPA**: Data access layer
- **SpringDoc OpenAPI**: Automatic API documentation
- **Swagger UI**: Interactive API documentation interface
- **MySQL**: Database backend

## Dependencies

**pom.xml**:
```xml
<dependencies>
    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    
    <!-- Spring Web MVC -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    
    <!-- SpringDoc OpenAPI (Swagger) -->
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>3.0.1</version>
    </dependency>
    
    <!-- MySQL Connector -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

## Application Configuration

**application.properties**:
```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/employee_directory
spring.datasource.username=springstudent
spring.datasource.password=springstudent

# SpringDoc OpenAPI Configuration
springdoc.swagger-ui.path=/my-ui.html      # Custom Swagger UI path
springdoc.api-docs.path=/my-api-docs       # Custom API docs JSON path

# Optional: Additional OpenAPI configurations
springdoc.api-docs.enabled=true            # Enable API docs (default)
springdoc.swagger-ui.enabled=true          # Enable Swagger UI (default)
springdoc.cache.disabled=false             # Cache configuration
```

## OpenAPI/Swagger Integration

### 1. **Automatic API Documentation**
SpringDoc OpenAPI automatically scans your Spring Boot application and generates OpenAPI 3.0 specifications based on:
- REST controller annotations (`@RestController`, `@RequestMapping`, etc.)
- Entity classes and their fields
- Method parameter and return types
- Spring Data JPA repository interfaces

### 2. **Access Points**

| Resource | Default URL | Custom URL (as configured) |
|----------|-------------|----------------------------|
| Swagger UI | `http://localhost:8080/swagger-ui.html` | `http://localhost:8080/my-ui.html` |
| OpenAPI JSON | `http://localhost:8080/v3/api-docs` | `http://localhost:8080/my-api-docs` |
| OpenAPI YAML | `http://localhost:8080/v3/api-docs.yaml` | Not customized |

### 3. **Custom Paths Explained**
- `springdoc.swagger-ui.path=/my-ui.html`: Changes the Swagger UI endpoint
- `springdoc.api-docs.path=/my-api-docs`: Changes the JSON API documentation endpoint

### 4. **Swagger UI Features**
The generated Swagger UI provides:
- **Interactive API testing**: Execute API calls directly from the browser
- **Request/Response visualization**: See example payloads and responses
- **Model schemas**: View data structures for all entities
- **Authentication testing**: Support for various auth mechanisms
- **Download capability**: Export OpenAPI specification in JSON or YAML

## API Endpoints (Documented by Swagger)

The following endpoints are automatically documented:

### Employee Management API

| Method | Endpoint | Description | OpenAPI Tags |
|--------|----------|-------------|--------------|
| **GET** | `/api/employees` | Get all employees | `employee-controller` |
| **GET** | `/api/employees/{employeeId}` | Get employee by ID | `employee-controller` |
| **POST** | `/api/employees` | Create new employee | `employee-controller` |
| **PUT** | `/api/employees` | Update entire employee | `employee-controller` |
| **PATCH** | `/api/employees/{employeeId}` | Partial update employee | `employee-controller` |
| **DELETE** | `/api/employees/{employeeId}` | Delete employee | `employee-controller` |

## Architecture Layers

### 1. **Entity Layer (`Employee`)**
```java
@Entity
@Table(name = "employee")
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(name = "first_name")
    private String firstName;
    
    @Column(name = "last_name")
    private String lastName;
    
    private String email;
    // ... methods
}
```

### 2. **Repository Layer (`EmployeeRepository`)**
```java
@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Integer> {
    // Spring Data JPA provides CRUD operations
}
```

### 3. **Service Layer (`EmployeeService`)**
```java
@Service
public class EmployeeServiceImpl implements EmployeeService {
    private EmployeeRepository employeeRepository;
    
    @Override
    @Transactional
    public Employee save(Employee employee) {
        return employeeRepository.save(employee);
    }
    // ... other methods
}
```

### 4. **REST Controller (`EmployeeRestController`)**
```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeRestController {
    
    @GetMapping
    public ResponseEntity<List<Employee>> getAllEmployees() {
        return ResponseEntity.ok(employeeService.findAll());
    }
    
    @PostMapping
    public ResponseEntity<Employee> createEmployee(@RequestBody Employee employee) {
        employee.setId(0);
        return ResponseEntity.ok(employeeService.save(employee));
    }
    // ... other endpoints
}
```

## Using Swagger UI

### 1. **Access the Swagger UI**
Navigate to: `http://localhost:8080/my-ui.html`

### 2. **Explore API Endpoints**
- Expand the `employee-controller` section
- Click on any endpoint to see details
- View required parameters, request bodies, and response models

### 3. **Try Out an API Call**
1. Click on the `POST /api/employees` endpoint
2. Click the "Try it out" button
3. Modify the example JSON request body:
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com"
}
```
4. Click "Execute" to send the request
5. View the server response with status code and body

### 4. **View Models/Schemas**
Scroll down to the "Schemas" section to see:
- `Employee`: The main entity model
- Response models for each endpoint

## API Documentation (JSON Format)

### Access OpenAPI Specification
```bash
# Download the OpenAPI JSON specification
curl http://localhost:8080/my-api-docs > openapi.json

# Or view it directly
curl http://localhost:8080/my-api-docs | jq .
```

### Key Sections in OpenAPI JSON:
```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "OpenAPI definition",
    "version": "v0"
  },
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/api/employees": {
      "get": { ... },
      "post": { ... }
    },
    "/api/employees/{employeeId}": {
      "get": { ... },
      "patch": { ... },
      "delete": { ... }
    }
  },
  "components": {
    "schemas": {
      "Employee": {
        "type": "object",
        "properties": {
          "id": { "type": "integer", "format": "int32" },
          "firstName": { "type": "string" },
          "lastName": { "type": "string" },
          "email": { "type": "string" }
        }
      }
    }
  }
}
```

## Advanced OpenAPI Configuration

### 1. **Custom API Information**
Add a configuration class to customize OpenAPI metadata:

```java
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("Employee Management API")
                .version("1.0.0")
                .description("API for managing employees in the organization")
                .contact(new Contact()
                    .name("API Support")
                    .email("support@example.com"))
                .license(new License()
                    .name("Apache 2.0")
                    .url("http://springdoc.org")));
    }
}
```

### 2. **Annotating Controllers for Better Documentation**
Enhance your REST controller with OpenAPI annotations:

```java
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.tags.Tag;

@RestController
@RequestMapping("/api/employees")
@Tag(name = "Employee Controller", description = "APIs for employee management")
public class EmployeeRestController {
    
    @GetMapping
    @Operation(summary = "Get all employees", description = "Returns a list of all employees")
    @ApiResponse(responseCode = "200", description = "Successful operation")
    public ResponseEntity<List<Employee>> getAllEmployees() {
        // implementation
    }
    
    @GetMapping("/{employeeId}")
    @Operation(summary = "Get employee by ID")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Employee found"),
        @ApiResponse(responseCode = "404", description = "Employee not found")
    })
    public ResponseEntity<Employee> getEmployee(@Parameter(description = "ID of employee to return") 
                                                @PathVariable Integer employeeId) {
        // implementation
    }
}
```

### 3. **Annotating Models**
```java
@Entity
@Table(name = "employee")
public class Employee {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Schema(description = "Unique identifier of the employee", example = "1")
    private int id;
    
    @Column(name = "first_name")
    @Schema(description = "First name of the employee", example = "John")
    private String firstName;
    
    @Column(name = "last_name")
    @Schema(description = "Last name of the employee", example = "Doe")
    private String lastName;
    
    @Schema(description = "Email address of the employee", example = "john.doe@example.com")
    private String email;
}
```

## Testing with Swagger UI

### Sample Test Scenarios:

1. **Create Employee**
  - Endpoint: `POST /api/employees`
  - Request Body:
    ```json
    {
      "firstName": "Alice",
      "lastName": "Smith",
      "email": "alice.smith@example.com"
    }
    ```
  - Expected: 200 OK with created employee

2. **Get All Employees**
  - Endpoint: `GET /api/employees`
  - Expected: 200 OK with list of employees

3. **Partial Update**
  - Endpoint: `PATCH /api/employees/{id}`
  - Request Body:
    ```json
    {
      "email": "updated.email@example.com"
    }
    ```
  - Note: Uses `JsonMapper` for partial updates

4. **Validation Testing**
  - Try sending invalid data (e.g., missing required fields)
  - Observe error responses

## Benefits of SpringDoc OpenAPI Integration

### 1. **Automatic Documentation**
- No manual documentation needed
- Always synchronized with code
- Real-time updates during development

### 2. **Interactive Testing**
- Test APIs without external tools (Postman, curl)
- Visual request/response formatting
- Built-in authentication testing

### 3. **Standard Compliance**
- OpenAPI 3.0 specification
- Industry standard for API documentation
- Compatible with many API gateways and tools

### 4. **Developer Experience**
- Reduced learning curve for API consumers
- Self-documenting API
- Easy discovery of available endpoints

## Production Considerations

### 1. **Security**
```properties
# Disable Swagger UI in production (if needed)
springdoc.swagger-ui.enabled=false
springdoc.api-docs.enabled=false

# Or restrict access to specific profiles
springdoc.swagger-ui.path=/my-ui.html
springdoc.api-docs.path=/my-api-docs
```

### 2. **Performance**
- API docs are generated at startup
- Consider caching for high-traffic applications
- Use `@Lazy` initialization if needed

### 3. **Customization**
- Group APIs by tags
- Add security schemes
- Include examples for requests/responses
- Add server configurations for different environments

## Troubleshooting

### Common Issues:

1. **Swagger UI not accessible**
  - Check if `springdoc-openapi-starter-webmvc-ui` is in dependencies
  - Verify no conflicting Spring Security configuration
  - Check custom path configuration

2. **API endpoints not showing**
  - Ensure `@RestController` annotations are present
  - Check method visibility (must be public)
  - Verify no conflicting request mappings

3. **Models not displaying**
  - Check entity class accessibility
  - Verify getters/setters are present
  - Ensure no circular references

## Sample Commands

```bash
# Start the application
./mvnw spring-boot:run

# Access Swagger UI
open http://localhost:8080/my-ui.html

# Download OpenAPI specification
curl http://localhost:8080/my-api-docs -o openapi.json

# Test an endpoint via command line
curl -X GET http://localhost:8080/api/employees
curl -X POST http://localhost:8080/api/employees \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Test","lastName":"User","email":"test@example.com"}'
```

This implementation demonstrates a professional Spring Boot application with comprehensive API documentation using SpringDoc OpenAPI and Swagger UI, providing both developers and API consumers with an excellent experience for understanding and testing the Employee Management API.