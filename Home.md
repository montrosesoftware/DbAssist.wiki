## Introduction

The project DbAssist provides a clean and simple way to solve the well-known issue with JVM adding improper time shift to dates, when saving to or reading from a database. This bug occurs when a local machine/server has time zone different than UTC0 set up. The solution differs depending on whether we use JPA Annotations or Hibernate Mapping files (.hbm) to define entities and their relations in the database.

The provided unit testing should be also treated as an example of how to use the classes provided with the DbAssist library. In order to run the unit tests you need to set up a database, so that the [Liquibase](www.liquibase.org) plugin used in DbAssist-commons project could create necessary schemas and tables. More details about how to install the project properly are available on the wiki Installation page.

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


### [Library installation](https://github.com/montrosesoftware/DbAssist/wiki/Building-the-project-from-the-source-code)
### [Abstract Repository overview](https://github.com/montrosesoftware/DbAssist/wiki/AbstractRepository-overview)
### [Building conditions](https://github.com/montrosesoftware/DbAssist/wiki/Building-conditions)
### [Using aggregate functions](https://github.com/montrosesoftware/DbAssist/wiki/Aggregate-functions)
### [Grouping and sorting](https://github.com/montrosesoftware/DbAssist/wiki/Grouping-and-specifying-order)

