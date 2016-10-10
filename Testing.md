# Tests
- Force programmer to design properly
- Untestable method signifies wrong design
- Self-documenting

## IntelliJ

- module settings -> modules -> create new folder tests and mark as test
- run with coverage ...

# Test Driven Development

# Frameworks

- Spock
- Groovy
- Arquillian
- jUnit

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