## Introduction

Dates and times are an area of software that seem easy until you actually work with them, especially across timezones and when databases and Java are involved. We created DbAssist to make it a little bit easier.

## The problem

Suppose our system has a User type. We want to save User instances to a database and read them back exactly as they were. To simplify the code example and eliminate any doubts, we inserted the example user record into the database manually using the following `SQL` query:
```sql
INSERT INTO users (id, name, created_at_utc) VALUES (1, 'John Smith', '1970-1-1 00:00:00.000')
```

### Entity class
`User.java`
```java
public class User {    
    private int id;
    private String name;
    private java.util.Date createdAtUtc;

    public User(int id, String name, java.util.Date createdAtUtc) {
        this.id = id;
        this.name = name;
        this.createdAtUtc = createdAtUtc;
    }

    //setters and getters
}
```

The `createdAtUtc` member variable will hold the date and time when we inserted the record into the database. We want this value to be in the UTC timezone so the system behaves the same regardless of where it runs, which is why we store it as a `java.util.Date`. Oracle [says](http://docs.oracle.com/javase/7/docs/api/java/util/Date.html): 
>[T]he Date class is intended to reflect coordinated universal time (UTC)... ." 

Perfect! Before we try to persist this entity with an ORM such as Hibernate, let's see what happens when we simply read the data using plain old JDBC. We are testing with Microsoft SQL Server, but results are similar on PostgreSQL and SAP (Sybase) ASE:

### Code example reading the record with UTC date from DB

`ReadDateZero.java`
```java
import java.sql.*;
import java.util.Date;

public class ReadDateZero {
    public static void main(String args[]) throws ClassNotFoundException, SQLException {
        Connection conn = setupJDBCAndConnect();

        //Read the date 0 from the DB
        PreparedStatement stmtRead = createSelectStatement(conn, 1);
        ResultSet rs = stmtRead.executeQuery();
        rs.next();

        java.util.Date dateExpected = new java.util.Date(0);
        java.util.Date dateRetrieved = new Date(rs.getTimestamp(3).getTime());

        System.out.println("Dates comparison result:"
                + "\nExpected:          " + dateExpected
                + "\nExpected as UTC0:  " + dateExpected.toGMTString()
                + "\nExpected as long:  " + dateExpected.getTime()
                + "\nActual:            " + dateRetrieved
                + "\nActual as UTC0:    " + dateRetrieved.toGMTString()
                + "\nActual as long:    " + dateRetrieved.getTime());

        conn.close();
    }

    private static PreparedStatement createSelectStatement(Connection conn, int userId) throws SQLException {
        String sql = "SELECT * FROM hbm.users WHERE id = ?";
        PreparedStatement stmt = conn.prepareStatement(sql);
        stmt.setInt(1, userId);
        return stmt;
    }

    private static Connection setupJDBCAndConnect() throws ClassNotFoundException, SQLException {
        Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
        String url = "jdbc:sqlserver://localhost;databaseName=test";
        String userName = "tester";
        String password = "test";
        return DriverManager.getConnection(url, userName, password);
    }
}
```

### Program results (the code run in different timezones)

Result of running the code in New York timezone (UTC-5, set by passing 'Duser.timezone=America/New_York` to JVM)
```
Dates comparison result:
Expected:          Wed Dec 31 19:00:00 EST 1969
Expected as UTC0:  1 Jan 1970 00:00:00 GMT
Expected as long:  0
Actual:            Thu Jan 01 00:00:00 EST 1970
Actual as UTC0:    1 Jan 1970 05:00:00 GMT
Actual as long:    18000000
```
The same code run with JVM timezone set to Central European Timezone (in other words: UTC+1):
```
Dates comparison result:
Expected:          Thu Jan 01 01:00:00 CET 1970
Expected as UTC0:  1 Jan 1970 00:00:00 GMT
Expected as long:  0
Actual:            Thu Jan 01 00:00:00 CET 1970
Actual as UTC0:    31 Dec 1969 23:00:00 GMT
Actual as long:    -3600000
```
### Conclusion

dadsdas


#TO REMOVE PART BELOW
`TZTest.java`
```java
    private PreparedStatement createInsertStatement(
            Connection conn, int userId, String name, java.util.Date createdAtUtc
        ) throws SQLException {
        String sql = "INSERT INTO users (id, name, created_at_utc) VALUES (?, ?, ?)";
        PreparedStatement stmt = conn.prepareStatement(sql);
        stmt.setInt(1, userId);
        stmt.setString(2, name);
        stmt.setTimestamp(3, createTimestamp(createdAtUtc));
        return stmt;
    }

    private PreparedStatement createSelectStatement(
            Connection conn, int userId
        ) throws SQLException {
        String sql = "SELECT * FROM users WHERE id = ?";
        PreparedStatement stmt = conn.prepareStatement(sql);
        stmt.setInt(1, userId);
        return stmt;
    }

    public static void main(String args[]) throws SQLException, ClassNotFoundException {
        // DB-specific JDBC configuration:
        Class.forName("org.postgresql.Driver");
        String url = "jdbc:postgresql://localhost/colin";
        Properties props = new Properties();
        props.setProperty("user","colin");

        // SAVE A RECORD TO THE DB:
	int userId = 1;
	String name = "Pindle Vasetit";
        java.util.Date createdAtUtc = new java.util.Date(0);
        try (Connection conn = DriverManager.getConnection(url, props);
             PreparedStatement stmt = createInsertStatement(conn, userId, name, createdAtUtc)
             ) {
		boolean isResultSet = stmt.execute();
        } catch (SQLException e) {
        }

        // NOW PULL IT BACK OUT:
	int idRetrieved;
	String nameRetrieved;
	java.util.Date createdAtUtcRetrieved;
	
        try (Connection conn = DriverManager.getConnection(url, props);
             PreparedStatement stmt = createSelectStatement(conn, userId);
	     ResultSet rs = stmt.executeQuery()
             ) {
            if (! rs.next())
                return;
            idRetrieved = rs.getInt(1);
            nameRetrieved = rs.getString(2);
            createdAtUtcRetrieved = rs.getTimestamp(3);
            java.util.Date d = new java.util.Date(createdAtUtcRetrieved.getTime());
            System.out.println("Expected: " + createdAtUtc + ", actual: " + d);
        } catch (SQLException e) {
            throw e;
        }
    }
```

We insert some data into the database and pull it back out. Here's the output when we run it on a laptop that's also hosting the database:

    Expected: Thu Jan 01 00:00:00 UTC 1970, actual: Thu Jan 01 01:00:00 CEST 1970

All seems well. We created a java.util.Date of zero, which is _defined_ to be 1/1/1970 00:00 UTC, and saved it into a TIMESTAMP column in the database. We then retrieve it back and copy it to a new java.util.Date. Printing it shows the time as 01:00 CEST instead of 00:00 UTC, but that's OK. The times represent the same moment, as CEST timezone is one hour ahead of UTC.

But what if we run the program from New York? We can simulate that by telling the JVM that we want to use a different timezone:

    java -cp .:postgresql-9.4.1211.jar -Duser.timezone=America/New_York TZTest

Here's the output:

    Expected: Wed Dec 31 19:00:00 EST 1969, actual: Thu Jan 01 01:00:00 EST 1970

Wait, is our program telling users in New York that the date was saved in the database as 1:00 EST, and also telling users in Poland that it was saved as 1:00 CEST? "EST" and "CEST" may look similar, but they represent timezones six hours apart!

What's going on?

# MORE TO WRITE

We configure Hibernate like this:

### HBM file
`User.hbm.xml`
```xml
<hibernate-mapping>
    <class name="com.montrosesoftware.dbassist.User" table="hbm.Users">
        <id name="id" type="integer">
            <column name="id" />
        </id>
        <property name="name" type="string" length="100" column="name"/>
        <property name="createdAtUtc" type="timestamp" column="created_at_utc"/>
    </class>
</hibernate-mapping>
```

To test it, we manually create a record in the *Users* table and read it into our POJO:

### Simple date read example
`Test 1`
```java
Configuration configuration = new Configuration().configure();
SessionFactory factory = configuration.buildSessionFactory();
Session session = factory.getCurrentSession();
Transaction transaction = session.getTransaction();
transaction.begin();

//insert a user
String sql = "INSERT INTO hbm.Users (id, name, created_at_utc)"
           + "VALUES (1, 'Adam Spring', '2016-06-12 14:54:15')"; // UTC by convention
Query query = session.createSQLQuery(sql);
query.executeUpdate();

//read it back
User user = (User) session.createCriteria(User.class).list().get(0);
System.out.print(user.getCreatedAtUtc().getTime());                       //date represented in miliseconds

transaction.rollback();
```


The article presents a clean and simple way to solve the well-known issue with JVM adding improper time shift to dates, when saving to or reading from a database. The issue does not occur at all on condition that all the components we are using in the project (servers, clients etc.) are set up in the same time zone. If at least one component has a different time zone (for example, we want to store dates in a database as UTC0, but leave the application servers in local time zone), then we experience unexpected time shift whenever we perform read/write operation. The solution differs depending on whether we use JPA Annotations or Hibernate Mapping files (.hbm) to define entities and their relations in the database.

The project source code including all the fixes and the associated unit tests for them is stored in the repository on github: `https://github.com/montrosesoftware/DbAssist`. The provided unit tests should be treated also as an example of how to use the classes provided with `DbAssist-jpa-commons` library.

## Explanation of the problem

The reason why we face the time zone shift is because when JDBC transfers a date from (or to) the SQL date type to the java.util.Date type, it by default treats that date as a local one (by local we mean the JVM default time zone). What is more, such a situation takes place even if the DB contains information about the date timezone. It means that whatever dates we are trying to read from/write to a DB will be misinterpreted if the local time zone is different than the timezone in which the dates are stored.

Let's look at the following examples in order to explain this issue. We want to store our dates in UTC, but the application servers are in a different timezone.

### Entity class
`User.java`
```java
public class User {
    
    private int id;
    private String name;
    private Date createdAtUtc;

    public User() {
    }

    public User(int id, String name, Date createdAtUtc) {
        this.id = id;
        this.name = name;
        this.createdAtUtc = createdAtUtc;
    }

    //setters and getters
}
```

### HBM file
`User.hbm.xml`
```xml
<hibernate-mapping>
    <class name="com.montrosesoftware.dbassist.User" table="hbm.Users">
        <id name="id" type="integer">
            <column name="id" />
        </id>
        <property name="name" type="string" length="100" column="name"/>
        <property name="createdAtUtc" type="timestamp" column="created_at_utc"/>
    </class>
</hibernate-mapping>
```

### Simple date read example
`Test 1`
```java
Configuration configuration = new Configuration().configure();
SessionFactory factory = configuration.buildSessionFactory();
Session session = factory.getCurrentSession();
Transaction transaction = session.getTransaction();
transaction.begin();

//insert one user
String sql = "INSERT INTO hbm.users (id, name, created_at_utc)"
           + "VALUES (1, 'Adam Spring', '2016-06-12 14:54:15')";
Query query = session.createSQLQuery(sql);
query.executeUpdate();

//read one user
User user = (User) session.createCriteria(User.class).list().get(0);
System.out.print(user.getCreatedAtUtc().getTime());                       //date represented in miliseconds

transaction.rollback();
```

This example is pretty straightforward. All we did was to write one user record into the DB (using plain SQL) and then read it using Hibernate's `createCriteria`. The key part to understand is that the date can be equivalently expressed as a number of milliseconds since January 1, 1970 00:00:00 GMT. In order to obtain that number we are using [`getTime`](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html#getTime--) method.

The output shown in the console after running the code was:
```
1465754055000
```

Then, we changed the time zone of our OS from CEST to EDT and run the code again. The result is quite surprising:
```
1465736055000
```

As we can see, both numbers are different. It means that they represent different 'points' in time; even though in both cases we are saving the same date to the DB. 

The surprising and potentially dangerous implications of this issue is that we would read a completely different date (a number of milliseconds since the aforementioned date 0) for every single time zone. In such case, it would be impossible to safely rely on the dates kept in the DB in a system interacting with applications in multiple locations from different time zones in the world.

### Write a UTC0 date into a DB
`Test 2`
```java
Configuration configuration = new Configuration().configure();
SessionFactory factory = configuration.buildSessionFactory();
Session session = factory.openSession();
Transaction transaction = session.beginTransaction();

//prepare date
String createdAtUtcStr = "2016-04-24 9:54:23";
DateFormat format = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
format.setTimeZone(TimeZone.getTimeZone("UTC"));
Date date = format.parse(createdAtUtcStr);

//prepare test user to save into DB
String name = "Montrose";
User user = new User(1, name, date);

//save using Hibernate
session.save(user);

//save using native SQL
String sql = "INSERT INTO hbm.users (id, name, created_at_utc) VALUES ('2', '"
             + name + "', '" + createdAtUtcStr + "')";
Query query = session.createSQLQuery(sql);
query.executeUpdate();

session.flush();
transaction.commit();
session.close();
factory.close();
```

In the example above, we are saving the same 9:54 UTC0 date into a DB using two approches: one using Hibernate and another using native SQL query. What we expect to be saved into a DB is two User entities the times of which are equal to 9:54 (their only difference should be `id`).

The actual data saved into the DB is quite different though:

![Test 2](http://i.imgur.com/23b35L9.png "Result for Test 2")

As we can see, Hibernate failed to save the date time correctly (first record), while the date inserted by a plain SQL query (second record) is correct. So what happened? Since our location is in UTC+2 time zone, the local time of such a date is 11:54 UTC+2. However, when we save it to the DB using Hibernate, the DB receives the date as it is (11:54). From the point of view of DB, we just saved a 11:54 UTC0 date, which of course is not a correct result. 

In case of plain SQL, we are saving a correct 9:54 date `String` and it is exactly what is saved to the DB. This is why even though we wanted to save the same dates into the DB, we ended up with two different ones.

To emphasize the importance of this issue, let's think of an application using a single DB and multiple servers in many different time zones. In such case, the dates we save into the DB would be incorrectly affected by the varying time zone shifts, ending up in an unreliable and inconsistent data.

### Read a UTC0 date from a DB
`Test 3`
```java
Configuration configuration = new Configuration().configure();
SessionFactory factory = configuration.buildSessionFactory();
Session session = factory.openSession();
Transaction transaction = session.beginTransaction();

//set up the data
String createdAtUtcStr = "2016-04-24 9:54:23";
String insertSql = "INSERT INTO hbm.users (id, name, created_at_utc) VALUES ('" + 3 + "', 'Montrose', '" + createdAtUtcStr + "')";
Query insertQuery = session.createSQLQuery(insertSql);
insertQuery.executeUpdate();
session.flush();

//read using Hibernate
User user = (User) session.createCriteria(User.class).list().get(0);
DateFormat format = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
format.setTimeZone(TimeZone.getTimeZone("GMT"));
System.out.println("Id:   " + user.getId());
System.out.println("Name: " + user.getName());
System.out.println("Date read:  " + user.getCreatedAtUtc());
System.out.println("Date UTC0:  " + format.format(user.getCreatedAtUtc()));

session.flush();
transaction.commit();
session.close();
factory.close();
```
In this example we want to read one User entity data from the DB using Hibernate. As proven in the first example, the plain SQL query inserts the date correctly to the DB:

![Test 3](http://i.imgur.com/RNS5meK.png)

We would expect that the date read will be equal to 9:54 UTC0. However, the console output is following:
```
Id:   3
Name: Montrose
Date read:  2016-04-24 09:54:23.0
Date UTC0:  2016-04-24 07:54:23
```

At first glance our result seems to be correct. We saved 9:54 UTC0 time into a DB and a result read by Hibernate is 9:54. Unfortunately, it is considered to be a local date, since JVM simply interpreted read 9:54 as a 9:54 UTC+2 time (`Date read`). The issue becomes even more obvious once we convert this time to UTC0 (`Date UTC0`), which after printing turns out to be 7:54 UTC0.

In other words, our UTC0 date ended up with a 2 hour shift even though we did not modify it at all. Again, one should consider the application case with multiple servers in different time zones using the same DB, where depending on the local time zone of the server, we read completely incorrect and inconsistent data.

## Our solution

We would like to present our approach to fix the time zone shift which we believe handles it in an elegant and universal way.

### Partial solution

In order to make sure Hibernate does not fail to read/write dates properly, we forced him to treat the date types from SQL as our custom UTC date type, which extends the suitable type from Hibernate. The fix differs a bit depending on whether we use JPA Annotations or Hibernate .hbm files, but the essence of the solution is quite straightforward: we are creating a layer between Hibernate and JVM which overrides the setters and getters of such a type so that the dates are interpreted correctly by JVM.

To illustrate it, let’s look at the following date type class used in .hbm approach fix:

`UtcDateType.java`
```java
import org.hibernate.type.DateType;
public class UtcDateType extends DateType {

    private static final TimeZone UTC = TimeZone.getTimeZone("UTC");

    @Override
    public Object get(ResultSet rs, String name) throws SQLException {
        return rs.getDate(name, Calendar.getInstance(UTC));
    }
	
    @Override
    public void set(PreparedStatement st, Object value, int index) throws SQLException{...}
    ...
}
```

To instruct Hibernate to use this type, we use the following line inside the entity .hbm file:

`User.hbm.xml`
```xml
<property name="createdAt" type="com.montrosesoftware.dbassist.types.UtcDateType" column="created_at"/>
```

In case of JPA annotations, we use a different date type class, because we override the different methods. Also, we use `@TypeDef` annotations to map standard date types into our custom ones:

`package-info.java`
```java
@TypeDef(name = "UtcDateType", defaultForType = Date.class, typeClass = UtcDateType.class),
package com.montrosesoftware.dbassist.types;
```

That being said, in order to actually apply the fix in case of JPA Annotations, all you have to do is to add Maven dependency to the fix (see [link](https://github.com/montrosesoftware/DbAssist/wiki)).

In case of most versions, the fix is a bit too long to include in this short article, but the idea is similar. It involves creating a class overriding the `AbstractSingleColumnStandardBasicType<Date>` abstract class and overriding `getBinder` and `getExtractor` methods so that Hibernates treats dates as UTC. The full code for the fix is on project's github.

### Full solution
The fixes presented in the previous section do not work in one case: when we use Hibernate with Spring `Specification` class to specify the SQL `WHERE` conditions. The problem is that when we create predicates in a standard way, Hibernate applies misinterpreted date values to build SQL query. Therefore we need to separately specify `WHERE` conditions and later assign proper date values into the query using `TypedQuery.setParameter` method. 

The commented out part shows the standard way to use it. As mentioned before, the standard way would fail and add improper time shift to `utcDate`:

Using `Specification`:
```java
CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
CriteriaQuery<User> criteriaQuery = criteriaBuilder.createQuery(User.class);
Root<User> userRoot = criteriaQuery.from(User.class);

//Specification<User> specs = (root, query, cb) ->
//        cb.equal(root.get("createdAt"), utcDate);
String paramName = "pn";
Specification<User> specs = (root, query, cb) ->
          cb.equal(root.get("createdAt"), cb.parameter(Date.class, paramName));

Predicate predicate = specs.toPredicate(userRoot, criteriaQuery, criteriaBuilder);
criteriaQuery.where(predicate);

//TypedQuery<User> typedQuery = entityManager.createQuery(criteriaQuery);
typedQuery.setParameter(paramName, utcDate);

List<User> results = typedQuery.getResultList();
```

Unfortunately, using such a fix makes the code less readable and more difficult to maintain. Therefore we recommend using the next option.

In order to make our solution complete, we introduced `DbAssist-jpa-commons` library with the classes `ConditionsBuilder` and `AbstractRepository` which allow us to easily create complex logical combinations of conditions and at the same time handle necessary time zone conversions.

The code below shows how to use `ConditionsBuilder` class to achieve exactly the same result as in the example above:
```java
ConditionsBuilder conditionsBuilder = new ConditionsBuilder();
Condition cond = conditionsBuilder.equal("createdAt", utcDate);
conditionsBuilder.apply(cond);
List<User> results = uRepo.find(conditionsBuilder);
```

## Summary
The article presents our approach to fix popular JVM time shift issue and also introduces our custom conditions library, which allows us to easily apply complex conditions on the query. It handles all the necessary time zone handling between JVM and DB automatically, so there is no need to do it manually. In addition, the whole library is open source and offers much easier way to control the conditions we want to put on the query.

It is worth mentioning the fact that the library has been successfully deployed and used in a project we have been developing for one of our biggest banking clients. It proved itself to be reliable and easily extensible when needed.

The full code with usage examples can be found on our [github](https://github.com/montrosesoftware/DbAssist). If you just want to install the fix, follow the instructions on [wiki homepage](https://github.com/montrosesoftware/DbAssist/wiki). From the same website, you can access more examples and a tutorial for `DbAssist-jpa-commons library`.

## Supported versions

### Hibernate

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

### Spring Boot

`1.2.2.RELEASE`
`1.4.0.RELEASE`

### Microsoft JDBC SQL Driver

`4.0`
`4.1`
`4.2`

## Alternative approaches

There are a couple of alternative approaches that you could use to fix the time shift issue. We will quickly introduce them below.

### Using `varchar`

One solution, commonly mentioned on for example StackOverflow, involves storing the dates inside the DB as `varchar`. It requires explicit conversion from `String` to `Date` and vice versa for read/write.

### Setting the default timezone

Some Hibernate users propose a quick fix for these issues. Namely, they propose changing the default time zone of JVM for the entire app to UTC0. It means that the local dates are equal to UTC0 dates in JVM, so we get rid of the read/write date time shift.

However, we do not consider this fix as a good programming practice. It requires meddling in the application JVM settings, which generally is not a great idea and may cause unexpected problems in the future.

### Setting up JDBC time zone

Some DB engines (e.g. MySQL) allow us to pass a specific time zone to a JDBC driver in order to force it to automatically perform time shift conversions.

### Annotations inside entity

This approach is very similar to ours and can be achieved by creating a custom UTC date type and annotating each `Date` field in the entity classes with the following code:
```java
@org.hibernate.annotations.Type(CustomUtcDateType)
```
The disadvantage of this approach is that we have to modify each entity class so that it maps all `Date` fields.

### Using `hibernate-8java` for Hibernate 5 and Java 8

If working with Hibernate 5 and Java 8, it is possible to use the `hibernate-8java` Maven dependency which provides the mapping between the standard SQL Date/Time and the supported Java 8 Date/Time classes.

For more details refer to [link](https://docs.jboss.org/hibernate/orm/5.0/userguide/html_single/Hibernate_User_Guide.html).