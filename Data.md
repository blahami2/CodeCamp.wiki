# SQL

## Java Persistance API (JPA)

### Entity

- Annotation `@Entity`
- Must have noargs public constructor
- Must not be final nor have its methods final
- Remote => must be Serializable
- Attributes must not be final, must be private, protected or package-private and offer getter/setter methods

#### Multiplicity and direction (relations)

- One-to-one
- One-to-many
- Many-to-one
- Many-to-many
- Unidirectional
- Bidirectional
- ...
- **Direction** defines who know about who - the directin of access

#### Id

- Must have annotation `@Id`
- Can have `@GeneratedValue(strategy = GenerationType.AUTO)` etc.

### EntityManager = peristence context

- Base service for all persistant operations - controls mapping, communication, data transfer/sychronization, lifecycle
- Annotation `@PersistenceContext`
- There shlould be **exactly one**
- Connection between instance in memory and database
- Open/close operations

1. Transaction-scoped persistence context
1. Extended persistence context

## Databases

### [H2](http://www.h2database.com/html/main.html)

- In-memory/file-based
- Lightweight embedded
- Full SQL support

## Libraries

### Hibernate

### [JDBI](http://jdbi.org/)

- Fluent API
- SQL Object API

# NoSQL

## KeyValu

## Document

### MongoDB

## Graph

### Neo4j

## Column

### Cassandra

#### Data model
- KeySpace name -> ColumnFamilies
- ColumnFamily name -> Rows
- Row key -> Columns
- Column -> Value

#### Description
- Variable number of columns
- CQL (Cassandra Query Language)
- Does not support JOIN nor nested SELECT

## Multimodal