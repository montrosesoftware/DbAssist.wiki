## Installation of the fix

### Add dependency

In order to fix the issue with date shift, you need to determine first if you want to use JPA annotations or .hbm files. Depending on your choice, use one of the following:

#### For JPA Annotations:

```xml
<dependency>
    <groupId>com.montrosesoftware</groupId>
    <artifactId>DbAssist-5.2.2</artifactId>
    <version>1.0-RELEASE</version>
</dependency>
```

#### For HBM files:

```xml
<dependency>
    <groupId>com.montrosesoftware</groupId>
    <artifactId>DbAssist-hbm-3.6.10</artifactId>
    <version>1.0-RELEASE</version>
</dependency>
```


The list of supported Hibernate versions and their fix counterparts is in the table below:

| Hibernate version | HBM                  | JPA    |
| :---------------- |:--------------------:| :-----:|
| 3.3.2.GA          | `DbAssist-hbm-3.3.2` | N/A |
| 3.6.10.Final      | `DbAssist-hbm-3.6.10`| N/A |
| 4.2.21.Final      | `DbAssist-4.2.21`    | `DbAssist-4.2.21`|
| 4.3.11.Final      | `DbAssist-4.3.11`    | `DbAssist-4.3.11`|
| 5.0.10.Final      | `DbAssist-5.0.10`    | `DbAssist-5.0.10`|
| 5.1.1.Final       | `DbAssist-5.1.1`     | `DbAssist-5.1.1` |
| 5.2.2.Final       | `DbAssist-5.2.2`     | `DbAssist-5.2.2` |

## Installation of the full project

The project consists of three main parts: the fixes for different entity mapping method and Hibernate versions, their testing modules and the utility classes for JPA.

```
DbAssistBuilder (root)

    DbAssist-4.2.21        |
    DbAssist-4.3.11        |
    ...                    | 
    DbAssist-5.2.2         } fixes
    DbAssist-hbm-3.3.2     |
    DbAssist-hbm-3.6.10    |


    DbAssist-test-commons  |
    DbAssist-hbm-tester    } testing modules
    DbAssist-jpa-tester    |


    DbAssist-jpa-commons   | utility classes ConditionsBuilder, AbstractRepository etc.
    
```

The project `DbAssist-test-commons` contains the shared code between two fixes (for annotations and .hbm files) and also uses liquibase plugin to automatically setup the SQL test database with proper tables and fields, so that the unit tests can be run.

### Building and testing the project with unit tests

In order to run the tests for all the supported hibernate versions and both entity mapping methods, use the command 
```
mvn install
```
in the `DbAssistBuilder` project. 

It will first build the projects for all the fixes, then build the projects for testing and their dependencies, and finally it will run the tests for each Hibernate and fix version separately. We are using the Groovy script and Maven custom plugin to perform these steps correctly and in a proper order.

Specify which tests to run for either JPA or HBM case by adding or removing `<param>` tag in `DbAssist-jpa-tester` .pom file.

### Pre-requirements

Before starting building, add `mvn` to the `PATH` environmental variable and also set up the database, as explained in the next section.

#### Installation of SQL JDBC driver

Install Microsoft JDBC Driver 4.0 from link `https://www.microsoft.com/en-us/download/details.aspx?id=11774`
Installation can be done by changing the `.jar` name to `sqljdbc4-4.0.jar` and install that jar into Maven local repository `\.m2\repository\com\microsoft\sqlserver\sqljdbc4\4.0\`


/////TO BE FINISHED !!!!
If you would like to use a different database engine please include it's JDBC driver dependency in the following project: 
* 'DbAssist-test-commons

Then update the following files:
* `DbAssist-test-commons\src\main\resources\liquibase.properties` (for creating schemas and tables)
* `DbAssist-hbm-tester\src\main\resources\hibernate.cfg.xml` (for HBM test cases)
* `DbAssist-jpa-tester\src\test\resources\config\application.properties` (for Spring settings in JPA testers)

Then update 
#### Configuring the database for unit tests

The unit tests in DbAssist use the external DB to test its functionality.

You need to set up the connection settings and credentials used to connect to your DB in following files:
* `DbAssist-test-commons\src\main\resources\liquibase.properties` (for creating schemas and tables)
* `DbAssist-hbm-tester\src\main\resources\hibernate.cfg.xml` (for HBM test cases)
* `DbAssist-jpa-tester\src\test\resources\config\application.properties` (for Spring settings in JPA testers)

### Testing the project for only one version

The testing of a single version of the fix can be achieved by temporarily overriding for example `DbAssist-jpa-tester` .pom file (for JPA case) and changing the following line.
```
<montrosesoftware.version>DbAssist-5.2.2</montrosesoftware.version>
```
