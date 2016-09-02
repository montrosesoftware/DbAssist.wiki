## Installation of the fix

In order to fix the issue with Hibernate, you need to determine first if you want to use JPA annotations or .hbm files. Depending on your choice, use one of the following:

### For JPA Annotations:

```xml
<dependency>
    <groupId>com.montrosesoftware</groupId>
    <artifactId>DbAssist-5.2.2</artifactId>
    <version>1.0-RELEASE</version>
</dependency>
```

### For HBM files:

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

`DbAssist-jpa-testcases` requires installation of the project `DbAssist-commons`, which contains shared code between two fixes (for annotations and .hbm files) and also uses liquibase plugin to automatically setup the SQL test database with proper tables and fields, so that unit tests can be run.

### Configuring the database for unit tests

The unit tests in DbAssist use the external DB to test its functionality. Therefore it is needed that you install for example Microsoft SQL Server before running them. 

#### Settings
You need to set up the connection settings and credentials used to connect to your DB in following places:
* `\DbAssist-commons\src\main\resources\liquibase.properties` (for creating schemas and tables)
* `\DbAssist-hbm-tester\src\main\resources\hibernate.cfg.xml` (for HBM test cases)
* `\DbAssist-jpa-testcases\src\test\resources\config\application.properties` (for Spring settings in JPA testers)

#### Using liquibase plugin to set up DB
In order to create all the necessary schemas and tables run the command `mvn install` in the project `DbAssist-commons`.

