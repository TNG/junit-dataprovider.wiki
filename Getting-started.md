**TODO** provide features of **JUnit5** (see [Migration guides](./wiki/Migration-guides) for now). Sorry for the inconvenience.

----


Requirements
-----------

The [junit-dataprovider][] requires a [JVM][]-compatible development environment, such as [Java][], [Groovy][], [Scala][], ... and you have to provide [JUnit][].

### junit-dataprovider 1.*

* [1.0.0][] to [1.13.1][] 
* compatible with [JUnit][] [4.8.2][] [4.9][], [4.10][], [4.11][] and [4.12][] on [JVM][] 5.0 and above.

### junit-dataprovider 2.*

* since [2.0][]
* compatible with JUnit4 (JVM 5.0 and above) and JUnit5 (JVM 8 and above)

#### JUnit4

* since [2.0][]
* [junit4-dataprovider][]
* still compatible with [JUnit][] [4.10][] to [4.12][] on [JVM][] 6 and above

#### JUnit5

* since [2.0][]
* [junit-jupiter-dataprovider][] 
  * compatible with [JUnit-Jupiter][] [5.0.0][] and above on [JVM][] 8 and above
* [junit-jupiter-params-dataprovider][] 
  * compatible with [JUnit-Jupiter Parameterized Tests][] [5.0.0][] and above on [JVM][] 8 and above

For concrete JUnit5 versions, see [release notes](https://junit.org/junit5/docs/current/release-notes/index.html#release-notes).

[1.0.0]: https://github.com/TNG/junit-dataprovider/releases/tag/v1.0.0
[1.13.1]: https://github.com/TNG/junit-dataprovider/releases/tag/v1.13.1
[2.0]: https://github.com/TNG/junit-dataprovider/releases/tag/v2.0

[4.8.2]: http://search.maven.org/#artifactdetails|junit|junit-dep|4.8.2|jar
[4.9]: http://search.maven.org/#artifactdetails|junit|junit-dep|4.9|jar
[4.10]: http://search.maven.org/#artifactdetails|junit|junit-dep|4.10|jar
[4.11]: http://search.maven.org/#artifactdetails|junit|junit-dep|4.11|jar
[4.12]: http://search.maven.org/#artifactdetails|junit|junit|4.12|jar

[5.0.0]: http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.junit.jupiter%22%20AND%20v%3A%225.0.0%22

[junit4-dataprovider]: https://github.com/TNG/junit-dataprovider/tree/master/junit4
[junit-jupiter-dataprovider]: https://github.com/TNG/junit-dataprovider/tree/master/junit-jupiter
[junit-jupiter-params-dataprovider]: https://github.com/TNG/junit-dataprovider/tree/master/junit-jupiter-params

[JUnit-Jupiter]: https://junit.org/junit5/docs/current/user-guide/#dependency-metadata-junit-jupiter
[JUnit-Jupiter Parameterized Tests]: https://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests

Download
--------

All released (= tagged) versions are available at
[Maven Central Repository](http://search.maven.org/#search|ga|1|a%3A%22junit-dataprovider%22).
Following this link you can choose a version. For more information about a certain version, see
[release notes](#release-notes). Now either download it manually or see
the **Dependency Information** section how to integrate it with your dependency management tool or use one of the following excerpts for the most populare [Java](https://www.java.net/) build tools:

*Note:* The following example excerpts use [JUnit][] in version ```4.12``` and [junit-dataprovider][] in version ```1.10.0```. Please change this according to your preferences: 

### Gradle

```build.gradle``` :

```groovy
repositories {
    mavenCentral()
}

dependencies {
    // ...
    testCompile group: 'junit', name: 'junit', version: '4.12'
    testCompile group: 'com.tngtech.junit.dataprovider', name: 'junit4-dataprovider', version: '2.6'
    // ...
}
```

### Maven

```pom.xml``` :

```xml
    <dependencies>
        <!-- ... -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.tngtech.junit.dataprovider</groupId>
            <artifactId>junit4-dataprovider</artifactId>
            <version>2.6</version>
            <scope>test</scope>
        </dependency>
        <!-- ... -->
    </dependencies>
```

### Ivy

```ivy.xml``` :

```xml
    <dependencies>
        <!-- ... -->
        <dependency org="junit" name="junit" rev="4.12" />
        <dependency org="com.tngtech.junit.dataprovider" name="junit4-dataprovider" rev="2.6" />
        <!-- ... -->
    </dependencies>
```

Usage
-----

After including one of the above excerpts in your build file and refreshing your IDE, you simple can create a new [JUnit][] test and use the [junit-dataprovider][]:

```java
import static org.junit.Assert.*;

import org.junit.Test;
import org.junit.runner.RunWith;

import com.tngtech.java.junit.dataprovider.DataProvider;
import com.tngtech.java.junit.dataprovider.DataProviderRunner;
import com.tngtech.java.junit.dataprovider.UseDataProvider;

@RunWith(DataProviderRunner.class)
public class DataProviderTest {

    @DataProvider
    public static Object[][] dataProviderAdd() {
        // @formatter:off
        return new Object[][] {
                { 0, 0, 0 },
                { 1, 1, 2 },
                /* ... */
        };
        // @formatter:on
    }

    @Test
    @UseDataProvider("dataProviderAdd")
    public void testAdd(int a, int b, int expected) {
        // Given:

        // When:
        int result = a + b;

        // Then:
        assertEquals(expected, result);
    }
}
```
For more features and customization possibilities, see [Features](Features).

[junit-dataprovider]: ..
[JVM]: http://de.wikipedia.org/wiki/Java_Virtual_Machine
[Java]: https://www.java.net/
[Groovy]: http://groovy.codehaus.org/
[Scala]: http://scala-lang.org/
[JUnit]: http://junit.org/