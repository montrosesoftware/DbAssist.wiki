## Introduction

The project DbAssist provides a clean and simple way to solve the well-known issue with JVM adding improper time shift to dates, when saving to or reading from a database. This bug occurs when a local machine/server has time zone different than UTC0 set up. The solution differs depending on whether we use JPA Annotations or Hibernate Mapping files (.hbm) to define entities and their relations in the database.

The provided unit testing should be also treated as an example of how to use the classes provided with the DbAssist library. In order to run the unit tests you need to set up a database, so that the [Liquibase](www.liquibase.org) plugin used in DbAssist-commons project could create necessary schemas and tables. More details about how to install the project properly are available on the wiki Installation page.

### [Library installation](https://github.com/montrosesoftware/DbAssist/wiki/Installation)
### [Abstract Repository overview](https://github.com/montrosesoftware/DbAssist/wiki/AbstractRepository-overview)
### [Building conditions](https://github.com/montrosesoftware/DbAssist/wiki/Building-conditions)
### [Using aggregate functions](https://github.com/montrosesoftware/DbAssist/wiki/Aggregate-functions)
### [Grouping and sorting](https://github.com/montrosesoftware/DbAssist/wiki/Grouping-and-specifying-order)

