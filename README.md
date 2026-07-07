# URL Shortener

A Spring Boot REST API application that converts long URLs into shortened versions, with persistent storage and retrieval capabilities.

## Overview

This project provides a URL shortening service that:
- Accepts long URLs and generates short URL codes
- Stores URL mappings in a database
- Redirects short URLs to their original long URLs
- Validates URL format before processing
- Supports containerized deployment with Docker

## Technology Stack

- **Framework**: Spring Boot 4.1.0
- **Language**: Java 17
- **Build Tool**: Gradle
- **Database**: MySQL / H2 (in-memory for development)
- **ORM**: Spring Data JPA with Hibernate
- **Testing**: JUnit 5
- **Containerization**: Docker & Docker Compose

## Project Structure

```
src/
├── main/
│   ├── java/com/neueda/interview/urlshortener/
│   │   ├── controller/        # REST API endpoints
│   │   ├── service/           # Business logic
│   │   ├── repository/        # Data access layer
│   │   ├── model/             # JPA entities
│   │   ├── dto/               # Data transfer objects
│   │   ├── common/            # Utility classes
│   │   └── error/             # Custom exceptions
│   └── resources/             # Configuration files
└── test/
    └── java/                  # Unit and integration tests
```

## Features

- **URL Shortening**: Convert long URLs into short, unique codes
- **URL Retrieval**: Retrieve original URLs from short codes
- **URL Validation**: Validates URLs using Apache Commons Validator
- **Persistent Storage**: Stores URL mappings in MySQL database
- **RESTful API**: Standard HTTP endpoints for operations
- **Error Handling**: Custom error handling for invalid URLs

## System Design

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Client (Browser/API)                    │
└────────────────────────────┬────────────────────────────────┘
                             │ HTTP Requests
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Spring Boot Application                    │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │         REST Controller Layer                       │   │
│  │  ┌──────────────────┐      ┌──────────────────┐   │   │
│  │  │ POST /shorten    │      │ GET /{shortCode} │   │   │
│  │  └──────────────────┘      └──────────────────┘   │   │
│  └────────────┬─────────────────────────────┬────────┘   │
│               │                             │             │
│  ┌────────────▼─────────────────────────────▼────────┐   │
│  │         Service Layer (Business Logic)            │   │
│  │  ┌────────────────────────────────────────────┐  │   │
│  │  │         UrlService                         │  │   │
│  │  │  - URL Shortening Algorithm                │  │   │
│  │  │  - URL Validation                          │  │   │
│  │  │  - URL Retrieval Logic                     │  │   │
│  │  └────────────────────────────────────────────┘  │   │
│  └────────────┬─────────────────────────────┬───────┘   │
│               │                             │            │
│  ┌────────────▼─────────────────────────────▼────────┐  │
│  │         Utility/Common Layer                      │  │
│  │  ┌──────────────┐    ┌──────────────┐            │  │
│  │  │ShorteningUtil│    │UrlUtil       │            │  │
│  │  └──────────────┘    └──────────────┘            │  │
│  └────────────┬─────────────────────────────┬───────┘  │
│               │                             │           │
│  ┌────────────▼─────────────────────────────▼────────┐ │
│  │    Data Access Layer (Repository/JPA)            │ │
│  │  ┌──────────────────────────────────────────┐   │ │
│  │  │         UrlRepository                    │   │ │
│  │  │  - Save URL Mapping                      │   │ │
│  │  │  - Find by Short URL                     │   │ │
│  │  │  - Find by ID                            │   │ │
│  │  └──────────────────────────────────────────┘   │ │
│  └────────────┬─────────────────────────────┬──────┘ │
│               │                             │        │
└───────────────┼─────────────────────────────┼────────┘
                │                             │
                ▼                             ▼
        ┌──────────────────┐       ┌──────────────────┐
        │   MySQL Database │       │  H2 Database     │
        │   (Production)   │       │ (Development)    │
        └──────────────────┘       └──────────────────┘
```

### Component Architecture

#### 1. **REST Controller** (`UrlController`)
- **Endpoint**: `/shorten` (POST)
- **Endpoint**: `/{shortCode}` (GET)
- Validates incoming requests
- Handles HTTP response/request mapping
- Returns appropriate HTTP status codes

#### 2. **Service Layer** (`UrlService`)
- **Core Responsibility**: Business logic orchestration
- **Functions**:
  - Save shortened URL mappings
  - Retrieve original URL from short code
  - Manage URL validation workflows
  - Handle exception scenarios

#### 3. **Repository Layer** (`UrlRepository`)
- **Extends**: Spring Data JPA `CrudRepository`
- **Functions**:
  - Database CRUD operations
  - Query by short URL code
  - Database transaction management
  - JPA/Hibernate integration

#### 4. **Model/Entity** (`UrlEntity`)
- **Represents**: URL table in database
- **Properties**:
  - `id`: Primary key
  - `fullUrl`: Original long URL
  - `shortUrl`: Generated short URL code

#### 5. **Data Transfer Objects** (DTOs)
- `FullUrl`: Request DTO for URL shortening
- `ShortUrl`: Response DTO with shortened URL

#### 6. **Utility Classes**
- `ShorteningUtil`: Algorithm for generating short codes
- `UrlUtil`: URL parsing and manipulation helpers

#### 7. **Error Handling**
- `InvalidUrlError`: Custom exception for URL validation failures
- Global exception handling for REST endpoints

### Data Flow

#### Shortening a URL (POST /shorten)
```
1. Client sends: { "fullUrl": "https://example.com/long/url" }
   │
   ▼
2. UrlController receives request
   │
   ▼
3. Validate URL format using Apache Commons Validator
   │
   ├─ Invalid → Return 400 Bad Request
   │
   ▼
4. UrlService.shortenUrl(fullUrl) called
   │
   ▼
5. ShorteningUtil generates unique short code
   │
   ▼
6. Create UrlEntity with fullUrl and shortUrl
   │
   ▼
7. UrlRepository.save() persists to database
   │
   ▼
8. Return ShortUrl with full shortened URL path
   │
   ▼
9. Client receives: { "shortUrl": "http://localhost:8080/abc123" }
```

#### Retrieving Original URL (GET /{shortCode})
```
1. Client requests: http://localhost:8080/abc123
   │
   ▼
2. UrlController receives short code
   │
   ▼
3. UrlService.getFullUrl(shortCode) called
   │
   ▼
4. UrlRepository finds URL by short code
   │
   ├─ Not found → Return 404 Not Found
   │
   ▼
5. Return 302 Found with Location header
   │
   ▼
6. Client browser redirects to full URL
```

### Design Patterns Used

1. **MVC Pattern**
   - Model: `UrlEntity`
   - View: REST JSON responses
   - Controller: `UrlController`

2. **Repository Pattern**
   - `UrlRepository` abstracts data access
   - Enables easy testing and database switching

3. **Service Layer Pattern**
   - `UrlService` encapsulates business logic
   - Separates concerns from controller

4. **DTO Pattern**
   - `FullUrl` and `ShortUrl` for data transfer
   - Decouples API contract from entity structure

5. **Utility Pattern**
   - `ShorteningUtil` for reusable algorithms
   - `UrlUtil` for common URL operations

### Database Schema Design

```sql
┌─────────────────────────────────┐
│          url Table              │
├─────────────────────────────────┤
│ id (PK, Auto-Increment)         │
│ full_url (VARCHAR 2048)         │
│ short_url (VARCHAR 50, UNIQUE)  │
└─────────────────────────────────┘
```

**Indexing Strategy**:
- Primary Key on `id` (automatic)
- Unique constraint on `short_url` for O(1) lookup

### Scalability Considerations

#### Horizontal Scaling
- Stateless application design
- Load balancer compatible
- Multiple instances can run independently

#### Vertical Scaling
- Database connection pooling
- JPA query optimization
- Caching layer ready (Redis compatible)

#### Future Enhancements
- **Caching**: Add Redis for frequently accessed URLs
- **Database Sharding**: Distribute URLs across multiple databases
- **Batch Processing**: Handle bulk URL shortening requests
- **Analytics**: Track URL access patterns
- **Expiration**: Add TTL for temporary short URLs
- **Custom Short Codes**: Allow user-defined short URLs

### Error Handling Strategy

```
Request → Validation
           │
           ├─ Invalid URL → InvalidUrlError → 400 Bad Request
           │
           ├─ Malformed URL → MalformedURLException → 400 Bad Request
           │
           ├─ Short code not found → NoSuchElementException → 404 Not Found
           │
           └─ Server error → ResponseStatusException → 500 Internal Server Error
```

### Deployment Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  Docker Environment                       │
├──────────────────────────────────────────────────────────┤
│  ┌────────────────────┐         ┌────────────────────┐  │
│  │   API Container    │         │  MySQL Container   │  │
│  │  (Spring Boot App) │◄────────│  (Database)        │  │
│  │   Port: 8080       │         │  Port: 3306        │  │
│  └────────────────────┘         └────────────────────┘  │
│         │                               │                │
│         └───────────┬───────────────────┘                │
│                     │                                    │
│          urlshortener-mysql-network                      │
└──────────────────────────────────────────────────────────┘
```

## Prerequisites

- Java 17 or higher
- Gradle 7.x or higher
- Docker & Docker Compose (for containerized deployment)
- MySQL 8.0+ (optional, H2 is used by default for development)

## Installation

### Local Setup (H2 Database - Default)

1. **Clone the repository**
   ```bash
   git clone https://github.com/SriChaitanya1824/UrlShortneerJava.git
   cd UrlShort
   ```

2. **Build the project**
   ```bash
   ./gradlew build
   ```

3. **Run the application**
   ```bash
   ./gradlew bootRun
   ```

The application will start on `http://localhost:8080`

The H2 database console is available at `http://localhost:8080/h2-console`

### Docker Deployment

1. **Build and start containers**
   ```bash
   docker-compose up --build
   ```

   This will start:
   - Spring Boot API server on port 8080
   - MySQL database container

2. **Stop containers**
   ```bash
   docker-compose down
   ```

### Local Setup with MySQL

1. **Update configuration** in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/urldb?autoReconnect=true&failOverReadOnly=false&maxReconnects=10&useSSL=false
   spring.datasource.username=root
   spring.datasource.password=pa55w0rd
   ```

2. **Create MySQL database**
   ```bash
   mysql -u root -p < schema.sql
   ```

3. **Run the application**
   ```bash
   ./gradlew bootRun
   ```

## API Endpoints

### Shorten URL
**POST** `/shorten`

Request body:
```json
{
  "fullUrl": "https://www.example.com/very/long/url/that/needs/shortening"
}
```

Response:
```json
{
  "shortUrl": "http://localhost:8080/abc123"
}
```

**Status Codes:**
- `200 OK`: URL successfully shortened
- `400 Bad Request`: Invalid URL format
- `500 Internal Server Error`: Server error

### Retrieve Full URL
**GET** `/{shortCode}`

Redirects to the original long URL

**Status Codes:**
- `302 Found`: Redirect to original URL
- `404 Not Found`: Short code not found
- `500 Internal Server Error`: Server error

## Database Schema

The application uses a single `url` table:

```sql
CREATE TABLE `url` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `full_url` varchar(2048) DEFAULT NULL,
  `short_url` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB CHARSET=utf8mb4;
```

- **id**: Auto-incrementing primary key
- **full_url**: Original long URL (up to 2048 characters)
- **short_url**: Generated short URL code (up to 50 characters)

## Configuration

### Application Properties

- **H2 Console**: `spring.h2.console.enabled=true`
- **JPA DDL Auto**: `spring.jpa.hibernate.ddl-auto=update`
- **Datasource URL**: Configurable via `spring.datasource.url`

### Environment Variables (Docker)

- `SPRING_DATASOURCE_URL`: Database connection URL
- `SPRING_DATASOURCE_USERNAME`: Database username
- `SPRING_DATASOURCE_PASSWORD`: Database password

## Testing

Run all tests:
```bash
./gradlew test
```

Tests include:
- Unit tests for URL shortening utility
- URL validation tests
- Repository integration tests
- Controller integration tests

Test reports are generated in `build/reports/tests/test/`

## Dependencies

- **Spring Boot Starters**: Web, Data JPA, Actuator
- **Database**: MySQL Connector, H2
- **Validation**: Apache Commons Validator
- **JSON Processing**: Jackson Databind
- **Testing**: Spring Boot Test

## Docker Images

- **api.Dockerfile**: Spring Boot application container
- **db.Dockerfile**: MySQL database container

Both services communicate through a Docker network named `urlshortener-mysql-network`

## Troubleshooting

### Connection refused on port 8080
- Ensure the application is running: `./gradlew bootRun`
- Check if port 8080 is already in use

### H2 Console not accessible
- Verify `spring.h2.console.enabled=true` in application.properties
- Access via `http://localhost:8080/h2-console`

### Database connection errors
- Check MySQL service is running (for Docker: `docker-compose ps`)
- Verify credentials in environment variables
- Ensure database `urldb` exists

### Invalid URL errors
- Ensure URLs start with `http://` or `https://`
- Maximum URL length is 2048 characters

## Build Artifacts

- `build/libs/urlshortener-0.0.1-SNAPSHOT.jar`: Executable JAR file
- `build/reports/`: Test and problem reports

## Contributing

1. Create a feature branch
2. Make your changes
3. Run tests: `./gradlew test`
4. Submit a pull request

## License

This project is part of Neueda interview exercises.

## Contact

For questions or issues, please reach out to the project maintainer.

---

**Note**: The default development configuration uses H2 in-memory database. For production deployment, configure MySQL as described in the setup section.
