# Tests
- Force programmer to design properly
- Untestable method signifies wrong design
- Self-documenting

## IntelliJ

- module settings -> modules -> create new folder tests and mark as test
- run with coverage ...

# Test Driven Development

# Frameworks

- [Spock](http://spockframework.org/)
- [Groovy](http://groovy-lang.org/testing.html)
- [Arquillian](http://arquillian.org/)
- [jUnit](http://junit.org/junit4/)

## jUnit

- **@Before** - called before each single method, typically called `setUp()`
    - i.e. create directory
- **@After** - called after each single method, typically called `tearDown()`
    - i.e. remove directory
- **@Test** - marks method as a test method

### jUnit 4

- **assertThat()** - `java.junit.matchers.JUnitMatchers.*`
    - self-documenting, descriptive

### Annotations

- **@Ignore**
- **@Test(timeout=XYZ)** - fails when the timeout is exceeded
- **@Suite** - ...
- **@Parameters** - check junit4 github

# Mocking

## Stub

- Fake object
- The simpliest version possible with as little implementation as possible
- Reusable

## Mock

- Automatically generated class
- Class behaviour is described, not directly implemented
- More complex
- Smart defaults

## Frameworks

### [Mockito](http://mockito.org/)
- Fluent API
- Easy to use - wicked
- Enables mock state verification after test
- Remembers all interactions

#### Usage
```java
when(mocked.method(param)).thenReturn(something);
when(mocked.method(param2)).thenThrow(new SomeException());

verify(mocked).method(param);
```

### [PowerMockito](https://github.com/jayway/powermock/wiki/mockitousage) 
- multiple hacks for hard-to-test elements
- usually need for PowerMockito implies bad design
