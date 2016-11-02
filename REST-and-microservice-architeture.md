# REST API

- HTTP is RESTful
- Distributed architecture
- Protocol for data exchange
- Platform-independent
- Supports mime types (xml, json, pdf, svg, html, ...) 

## CRUD

- **C**reate, **R**ead, **U**pdate, **D**elete
- Basic operations for data exchange
- HTTP operations:
    - GET - retrieves data (idempotent, safe)
    - POST - inserts data 
    - PUT - updates data (idempotent)
    - DELETE - removes data (idempotent)

### Idempotence

- Operation, which has the same result for multiple calls (given that the resource itself is not changed from the outside between two requests)
- The resource itself is allowed to change (timestamp, etc.)

## Typical REST operations

- `GET`: `/resources` - retrieve (`select ...`)
- `GET`: `/resources/{id}` - filter and retrieve (`select ... where ...`)
- `POST`: `/resources/` - add (`insert ...`)
- `PUT`: `/resources/{id}` - filter and update (`update ... where ...`)
- `DELETE`: `/resources/{id}` - filter and delete (`delete ... where ...`)

## REST in Java

### [Spring Boot](https://spring.io/guides/gs/actuator-service/)

### [Jersey](https://jersey.java.net/)

- Simple REST APIs
- Lightweight framework
- Smple readable tests
- Does nothing else

## JSON in Java

### [Jackson](http://wiki.fasterxml.com/JacksonHome)

### [Gson](https://github.com/google/gson)

## Tools

### Postman

- Simple working with APIs
- Team sharing
- Automatic tests

# Microservices

- Small, independent deployment units
- Technology-independent
- Infrastructure-independent

## Architecture

- API Gateway
    - Delegates request to microservices
    - Handles authorization

# Resources
- Fielding, R. 2000. Architectural Styles and the Design of Network-based Software architectures

## Microservices

- TODO (lecture 2.11.2016)