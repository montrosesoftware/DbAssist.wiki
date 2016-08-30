## Installation

In order to fix the issue with Hibernate, you need to determine first if you want to use JPA annotations or .hbm files. Depending on your choice, use one of the following:

### For JPA Annotations:
To install a fix, just add the following dependency into your .pom file:

```xml
<dependency>
    <groupId>com.montrosesoftware</groupId>
    <artifactId>DbAssist-jpa</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

Apart from this project, you can also open DbAssist-jpa-tester project, which provides a set of unit tests for the fix and, what is more, shows how to use it properly when we want to specify more complicated conditions on the entity fields. Although it is not needed for your fix to work, it helps in understanding the rules and mechanisms used inside DbAssist-jpa fix.
DbAssist-jpa-tester requires installation of the project DbAssist-commons, which contains shared code between two fixes (for annotations and .hbm files) and also uses liquibase plugin to automatically setup the SQL test database with proper tables and fields, so that unit tests can be run.

### For HBM files:
To install a fix, just add the following dependency into your .pom file:

```xml
<dependency>
    <groupId>com.montrosesoftware</groupId>
    <artifactId>DbAssist-hbm</artifactId>
    <version>3.3.2.GA</version>
</dependency>
```

Similarly as in the case of JPA fix, if we want to unit test it, we can open and run the tests inside DbAssist-hbm-tester project (previously having installed DbAssist-commons)

