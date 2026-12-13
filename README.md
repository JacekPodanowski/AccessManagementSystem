# Access Management System

Door access in the cloud: doors, who may open them, and a log of every event. University project.

```
docker build -t access-management .
docker run -p 8080:8080 access-management
```

Or without Docker: `./mvnw spring-boot:run`. Data is an in-memory H2 database (console at `/h2-console`).

Java, Spring Boot, Spring Security, H2, Docker.
