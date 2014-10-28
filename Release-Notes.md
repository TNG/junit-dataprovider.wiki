All version binaries, sources and javadocs can be found via [Central Repository Search Engine](http://search.maven.org/) [here](http://search.maven.org/#search|gav|1|g%3A%22com.tngtech.java%22%20AND%20a%3A%22junit-dataprovider%22).

### next version (not released yet)

* ...

### [v1.9.3](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.9.3|jar) (27-Oct-2014)

* fixed filtering for newlines in test method description ([#41](../issues/41))
* avoid newlines in test method description by replacing them with their ```String``` counterparts ([#42](../issues/42))

### [v1.9.2](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.9.2|jar) (16-Sep-2014)

* added Travis builds for all supported junit-versions ([#37](../issues/37))
* ```@BeforeClass``` setup methods are executed before ```@DataProvider``` methods ([#22](../issues/22))
* allow widening conversions of primitive types automatically  ([#39](../issues/39))


### [v1.9.1](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.9.1|jar) (17-Aug-2014)

* fixed exception if dollar (```$```) is contained in ```@DataProvider``` parameters ([#34](../issues/34))
* fixed bug that ```ClassRules``` does not work anymore for [JUnit][] > 4.8.2 ([#35](../issues/35)) (by reverting ([#22](../issues/22)))


### ~~[v1.9.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.9.0|jar) (15-Aug-2014)~~

**!!!** Do not use this version as of ([#34](../issues/34)) and ([#35](../issues/35)), sorry for the inconvenience **!!!**

* improved error messages ([#31](../issues/21))
* added some helpful utility methods ([#21](../issues/21))
* made test name customizable via ```@DataProvider#format()``` ([#30](../issues/30))
* executing ```@BeforeClass``` before ```@DataProvider``` methods ([#22](../issues/22))
* split ```README.md``` and use wiki instead ([#32](../issues/32)) 


### [v1.8.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.8.0|jar) (11-Jul-2014)

* added ```splitBy```, ```convertNulls``` and ```trimValues```` parameter to ```@DataProvider``` ([#24](../issues/24))
* more fault tolerant filtering instead of explicitly maintain a black or white list ([#27](../issues/27))
* ```@DataProvider``` method can now optionally access corresponding ```FrameworkMethod``` via parameter ([#28](../issues/28))


### [v1.7.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.7.0|jar) (20-Jun-2014)

* implemented [#20](../issues/20) to use ```@DataProvider``` directly providing test data for test method
* support any type which have a single-argument ```String``` constructor for ```String[]``` dataprovider ([#26](../issues/26))
* removed some internal technical debts by refactoring ([#23](../issues/23)) and ([#25](../issues/25))


### [v1.6.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.6.0|jar) (26-Apr-2014)

* fixed bug in fix [#16](../issues/16) using IntelliJ ([#18](../issues/18) with merge [#19](../issues/19))
* added support for ```List<List<Object>>``` besides ```Object[][]``` for languages with native ```List``` support ([#17](../issues/17))


### [v1.5.2](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.5.2|jar) (10-Mar-2014)

* fixed ```IllegalArgumentException``` if using maven with category filter ([#16](../issues/16))


### ~~[v1.5.1](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.5.1|jar) (07-Mar-2014)~~

**!!!** Do not use this version as of ([#16](../issues/16)), sorry for the inconvenience **!!!**

* adjusted depedencies of uploaded 'pom.xml' (especially for [JUnit][] => 'provided') ([#15](../issues/15))
* added compatibility of ```DataProviderRunner``` with [JUnit][] ```Categories``` ([#14](../issues/14))
* added LICENSE.TXT with Apache License 2.0 ([#13](../issues/13))
* fixed MANIFEST.MF
* better error message for not parsable filter


### [v1.5.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.5.0|jar) (03-May-2013)

* added ability that dataprovider is located in a completely different class


### [v1.4.1](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.4.1|jar) (02-May-2013)

* fixed ```ClassCastException``` in ```formatParameter``` if array is of primitive type


### ~~[v1.4.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.4.0|jar) (01-May-2013)~~

**!!!** Do not use this version as of fixed bugfix in [v1.4.1](#v141-02-may-2013), sorry for the inconvenience **!!!**

* fixed issue with ability to run single junit-dataprovider row/method ([#11](../issues/11))
*  fixed appearence of "unrooted test" in JUnit Eclipse plugin ([#7](../issues/7))


### [v1.3.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.3.0|jar) (28-Apr-2013)

* ability to run single junit-dataprovider row/method ([#9](../issues/9))
* always show all parameters of junit-dataprovider in test method name ([#8](../issues/8))
* set username/password for MavenCentral conditionally ([#6](../issues/6))


### [v1.2.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.2.0|jar) (07-Mar-2013)

* enabled compatibility to junit v4.8.2
* added conditional signing [#4](../issues/4)


### [v1.1.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.1.0|jar) (02-Mar-2013)

* removed flag whether last parameter is an expected value
* refactoring that junt-dataprovider is testable and added a lot of tests
* transfered code to [TNG](https://github.com/TNG) ([#1](../issues/1), [#2](../issues/2) and [#3](../issues/3))


### [v1.0.0](http://search.maven.org/#artifactdetails|com.tngtech.java|junit-dataprovider|1.0.0|jar) (22-Feb-2013)

* initial release

[JUnit]: http://junit.org/