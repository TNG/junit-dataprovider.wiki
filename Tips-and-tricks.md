Mockito Rule
------------

If you want to use [Mockito][http://mockito.org/] with [JUnit][http://junit.org/] dataprovider, we would suggest using a ```Rule``` like 

```java
public class MockitoJUnitRule implements MethodRule {
    public Statement apply(Statement base, FrameworkMethod method, Object target) {
        MockitoAnnotations.initMocks(target);
        return base;
    }
}
```
(or inline into a base test class as ```public static class```) and using it by adding
```java
    @Rule
    public MockitoJUnitRule mockitoJUnitRule = new MockitoJUnitRule();
```
to the test class itself or only once into a base test class.
