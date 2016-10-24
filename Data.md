# SQL

## Java Persistance API (JPA)

### Entity

- Annotation `@Entity`
- Must have noargs public constructor
- Must not be final nor have its methods final
- Remote => must be Serializable
- Attributes must not be final, must be private, protected or package-private and offer getter/setter methods

### Context