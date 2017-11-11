* [Migration from v1 to v2](#Migration-from-v1-to-v2)
    * [Migration from v1 to v2 staying with JUnit4](#Migration-from-v1-to-v2-staying-with-JUnit4)
    * [Migration from v1 to v2 and from JUnit4 to JUnit Jupiter](#Migration-from-v1-to-v2-and-from-JUnit4-to-JUnit-Jupiter)
    * [Migration from v1 to v2 and from JUnit4 to JUnit Jupiter Parameterized Tests](#Migration-from-v1-to-v2-and-from-JUnit4-to-JUnit-Jupiter-Parameterized-Tests)

* [Migration to JUnit5](#Migration-to-JUnit5)
    * [Migration to JUnit Jupiter (requires at least v2)](#Migration-to-JUnit-Jupiter)
    * [Migration to JUnit Jupiter Parameterized Tests (requires at least v2)](#Migration-to-JUnit-Jupiter-Parameterized-Tests)
    * [JUnit5 Dataprovider Extension (external library)](#JUnit5-Dataprovider-Extension-external-library)


Migration from v1 to v2
-----------------------

### Migration from v1 to v2 staying with JUnit4

* Replace test dependency `com.tngtech.java:junit-dataprovider` with 
      `com.tngtech.junit.dataprovider:junit4-dataprovider`
* API is kept same but largely forwards calls to new core API


### Migration from v1 to v2 and from JUnit4 to JUnit Jupiter

* See [detailed migration information](./wiki/Migration-from-JUnit4-to-JUnit-Jupiter)


### Migration from v1 to v2 and from JUnit4 to JUnit Jupiter Parameterized Tests

* See [detailed migration information](./wiki/Migration-from-JUnit4-to-JUnit-Jupiter-Parameterized-Tests)


Migration to JUnit5
-------------------

There are three different approaches for using JUnit dataprovider with [JUnit5][]:

### Migration to JUnit Jupiter

* Requires JUnit dataprovider [v2.0][]
* Based on JUnit Jupiters `@TestTemplate`
* Full [JUnit4][] dataprovider replacement containing all features based on [JUnit Jupiter][]s engine
* Moderate migration path
* Supporting meta-annotations very well to provide custom, composed annotations
* For more details, see [below](#junit-jupiters-testtemplate))
* See [detailed migration information](./wiki/Migration-from-JUnit4-to-JUnit-Jupiter)


### Migration-to-JUnit-Jupiter-Parameterized-Tests

* Requires JUnit dataprovider [v2.0][]
* Based on JUnit Jupiters `@ParameterizedTest`
* [JUnit4][] dataprovider replacement based on [JUnit Jupiter Parameterized Tests][] (= [JUnit Jupiters][]s
  "dataprovider" approach)
* Moderate migration effort
* [JUnit Jupiter Parameterized Tests][] already contains the basic features of JUnit dataprovider natively
  (even if they are implemented differently)
* For more details, see [below](#junit-jupiters-parameterizedtest))
* See [detailed migration information](./wiki/Migration-from-JUnit4-to-JUnit-Jupiter-Parameterized-Tests)


### JUnit5 Dataprovider Extension (external library)

Another possibility to use [JUnit5][] is using the external library [JUnit5 Dataprovider Extension](junit5-dataprovider-extension). It is a lightweight approach with minimalistic migration effort introduced by [aburmeis](https://github.com/aburmeis), see [junit5-dataprovider-extension](https://github.com/aburmeis/junit5-dataprovider-extension). But it still requires [JUnit4][] on the classpath.



[JUnit5]: http://junit.org/junit5/
[v2.0]: ./releases/tag/v2.0
[JUnit Jupiter]: http://junit.org/junit5/
[JUnit Jupiter Parameterized Tests]: http://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests
[JUnit4]: http://junit.org/junit4/