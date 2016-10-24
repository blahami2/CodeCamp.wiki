# Description

## Tests
- Force programmer to design properly
- Untestable method signifies wrong design
- Self-documenting

## Test types

### Manual testing

- Performed manually by some person
- Flexible
- Time-consuming
- Possible human error

### Unit testing

- Automatic tests for individual units of code
- Does not test application as a whole
- **Isolated** - should not depend on the environment
- **Detailed with fast feedback** - provide detailed feedback about the result as soon as possible
- **Code coverage** - tests should cover most of the application's functionality (80% minimum line code coverage)
- **Quick** - time is money, build should not be too slow
- **Simple** - DAMP (Descriptive and Meaningful Phrases), as easy to understand as possible
- **Self-documenting** - tools usually support this (jUnit4, mockito - both simulate natural language)
- **Independent development** - ability to develop two mutually dependent components independently (interfaces, mocks, stubs)

### Integration testing

- Tests for component integration
- Groups of modules combined and tested together

### System testing

- Black-box testing
- Testing the system as a whole
- Testing overall performance, stability, security, ...

### Acceptance testing

- Testing based on client's requirements

## Components

### Stub

- Fake object
- The simpliest version possible with as little implementation as possible
- Reusable

### Mock

- Automatically generated class
- Class behavior is described, not directly implemented
- More complex
- Smart defaults

# Test Driven Development

- Development method
- Not just about testing

## Workflow

1. Write a test that fails (FAIL)
1. Make the code work (PASS)
1. Eliminate redundancy (REFACTOR)
1. Repeat

## Rules of TDD

1. You may not write production code until you have written a failing unit (or acceptance) test
    - First write tests and make sure they fail without the production code, only then write code that makes them pass
1. You may not write more of a unit (or acceptance) test than is sufficient to fail, and compilation failures are failures
    - Do not write very much code ahead, just write some test, fail, implement, pass, write another
1. You may not write more production code than is sufficient to pass the currently failing test
    - Do not write more code than is need to pass currently failing tests, go back to 1.

## Techniques

### Taking Baby Steps

1. Write a single test and make sure it fails (due to test assertion)
    - (optional: setup a timer for 2 minutes before starting)
1. Implement code in order to make test green (the smallest step possible - test requires function to return 0 on input of 1? Just return 0 while ignoring input)
    - (optional: if the timer rings and the test is still red or not ready yet, revert and start over, otherwise commit)
1. Refactor (if and only if the tests are green)
    - (optional: reset timer (2 minutes))
1. Move to 1.
    - (optional: if the timer rings and the refactoring is not complete, revert and start over, otherwise commit)

### Ping-pong

- See [Dependency injection](https://github.com/blahami2/CodeCamp/wiki/Testing#taking-baby-steps)
- Find a partner (pair-programming)
- One writes tests, the other implements
- As a tester
    - make the other one do as much implementing as possible
- As an implementer
    - be lazy, write as little code as possible, returning the exact output the tester expects is legal

## Resources

- [but UncleBob](http://butunclebob.com/): [TheThreeRulesOfTdd](http://butunclebob.com/ArticleS.UncleBob.TheThreeRulesOfTdd)
- [AgileData](http://agiledata.org): [Introduction to Test Driven Development](http://agiledata.org/essays/tdd.html)
- [Taking Baby Steps](http://blog.adrianbolboaca.ro/2013/03/taking-baby-steps/)

# Practical development

## IDE support

### IntelliJ

- module settings -> modules -> create new folder tests and mark as test
- run with coverage ...

## Manual testing

- System.out.println();
- Debugger

### Debugger

1. Place breakpoints at important lines of code (where you expect to see the interesting values)
1. See values of every variable in the scope
1. Step into/out
1. Traverse execution step by step 

## Tests

### Frameworks

- [Spock](http://spockframework.org/)
- [Groovy](http://groovy-lang.org/testing.html)
- [Arquillian](http://arquillian.org/)
- [jUnit](http://junit.org/junit4/)

#### jUnit

- **@BeforeClass** - called when?
- **@Before** - called before each single method, typically called `setUp()`
    - i.e. create directory
- **@Test** - marks method as a test method
- **@After** - called after each single method, typically called `tearDown()`
    - i.e. remove directory
- **@AfterClass** - called when?

##### jUnit 4

- **assertThat()** - `java.junit.matchers.JUnitMatchers.*`
    - self-documenting, descriptive

##### Annotations

- **@Ignore**
- **@Test(timeout=XYZ)** - fails when the timeout is exceeded
- **@Test(expected=Exception.class)** - fails when Exception is not thrown
- **@Suite** - ...
- **@Parameters** - see [jUnit4 github](https://github.com/junit-team/junit4/wiki/parameterized-tests)

## Mocking

### Frameworks

#### [Mockito](http://mockito.org/)
- Fluent API
- Easy to use - wicked
- Enables mock state verification after test
- Remembers all interactions

##### Usage
```java
// definitions
Iterator mockedIterator = mock(Iterator.class);
when(mockedIterator.next()).thenReturn("Output 1").thenReturn("Output 2"); // chaining returns into sequence
SomeAbstractClass mocked1 = mock( SomeAbstractClass.class, Mockito.CALLS_REAL_METHODS ); // mock abstract class with empty default implementations
SomeClass mocked = mock(SomeClass.class);
when(mocked.method(param, any())).thenReturn(something);
when(mocked.method(param2)).thenThrow(new SomeException());
doThrow(new SomeException()).when(mocked).returnVoidMethod();
// verifications
verify(mocked).method(param);
verify(mocked, times(1)).method(any()); // atLeast(...), atMost(...)
verify(mocked, never()).method(param2);
```

#### [PowerMockito](https://github.com/jayway/powermock/wiki/mockitousage) 
- multiple hacks for hard-to-test elements
- usually need for PowerMockito implies bad design

# Resources

- Pénzéš, Jiří. CodeCamp. 2016.
