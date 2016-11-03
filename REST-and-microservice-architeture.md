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
- Penzéš, Jiří. 2016. CodeCamp
- FIELDING, R. __Architectural Styles and the Design of Network-based Software architectures__. 2000. ISBN: 0-599-87118-0 

## Microservices

- __Microservices__ \[online\]. \[cit. 2016-11-03\]. Available from: [http://microservices.io/](http://microservices.io/)
- __Microservices__ \[online\]. FOWLER, Martin \[cit. 2016-11-03\]. Available from: [http://martinfowler.com/microservices/)](http://martinfowler.com/microservices/).
- HUSTON, Tom. __What are microservices__ \[online\]. \[cit. 2016-11-03\]. Available from: [https://smartbear.com/learn/api-design/what-are-microservices/](https://smartbear.com/learn/api-design/what-are-microservices/)
- RICHARDSON, Chris. __Introduction to microservice__ \[online\]. 2015 \[cit. 2016-11-03\]. Available from:  [https://www.nginx.com/blog/introduction-to-microservices/](https://www.nginx.com/blog/introduction-to-microservices/)
- NEWMAN, Sam. __Building Microservices__. 2015. ISBN: 978-1-4919-5035-7
