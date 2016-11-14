# Aspect Oriented Programming (AOP)

- Above OOP
- Somehow does stuff

## Spring [AspectJ](https://eclipse.org/aspectj/)

- Define some aspect
- Map it to method calls via some expression
- Calling such mathod (that match the expression) triggers the aspect method

```java
@Around(...)
public Object foo(){}
```

# Multithreading