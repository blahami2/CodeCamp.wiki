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
    - GET - retrieves data (idempotent?)
    - POST - inserts data 
    - PUT - updates data
    - DELETE - removes data (idempotent?)

## Typical REST operations

- `GET`: `/resources` - retrieve (`select ...`)
- `GET`: `/resources/{id}` - filter and retrieve (`select ... where ...`)
- `POST`: `/resources/` - add (`insert ...`)
- `PUT`: `/resources/{id}` - filter and update (`update ... where ...`)
- `DELETE`: `/resources/{id}` - filter and delete (`delete ... where ...`)

## Tools

### Postman

- Simple working with APIs
- Team sharing
- Automatic tests

# Resources
- Fielding, R. 2000. Architectural Styles and the Design of Network-based Software architectures