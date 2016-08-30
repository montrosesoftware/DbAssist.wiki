## Concept

The generic AbstractRepository class provides implementation of methods used to get whole entity, single attributes or group of attributes. It allows us to add conditions and fetch callbacks on the query. 

Let's see the setup with the example of the entity class `User.java`
```java
@Entity
@Table(name = "users", schema = "jpa")
public class User {

    @Id
    @Column(name = "id")
    private int id;

    @Column(name = "name")
    private String name;

    @Column(name = "created_at")
    private Date createdAt;
    
    //Setters and getters
    ...
}
```
Then we create a UserRepository extending AbstractRepository<User>:

```java
@Repository
public class UserRepo extends AbstractRepository<User> {

    public UserRepo() {
        super(User.class);
    }

    @PersistenceContext
    protected EntityManager entityManager;
    
    //methods using AbstractRepository methods to retrieve data from DB
    ...
}
```

It gives us the possibility to read data from DB using already implemented methods.

### `find`

The method takes three arguments:
* `ConditionsBuilder` 

* `FetchesBuilder`

* `OrderBy<T>`

It returns the list of entities which meet the conditions specified in `ConditionsBuilder` (look on Building conditions page) with the order specified by the third argument (look on Grouping and specifying order page). Also, it fetches the specified data using JOIN, so that we read the data (including joined entities) using one SQL query. We specify what data to fetch by using `FetchesBuilder`. The example is provided in the unit test project, DbAssist-jpa-tester.

### `findAttribute`

The method prepares the SQL query to read a specific attribute of the entity, applies fetch callbacks, conditions and sets specified order on the generated query. Then it runs the query and returns the list of the values read from the corresponding column in the DB.
It returns a list of entities meeting the conditions from the DB.

#### Parameters:

* `attributeName` - the name of the entity attribute to read from the database
* `selectDistinct` - specify whether duplicate query results will be eliminated
* `conditionsBuilder` - class containing conditions to apply on the query
* `fetchesBuilder` - class containing fetch callbacks to apply on the query
* `orderBy` - list of lambdas specifying order of the returned list

### `findAttributes`
The method prepares the SQL query to read a few specific attributes of the entity, applies fetch callbacks, conditions and sets the specified order on the generated query. Then it runs the query and returns the list of tuples (one tuple per found entity in the DB) containing the values read from the specified columns in the DB.

* `selectionList` - specifies which entity attributes to read or which aggregate methods to use
* `conditionsBuilder` - class containing conditions to apply on the query
* `fetchesBuilder` - class containing fetch callbacks to apply on the query
* `orderBy` - list of lambdas specifying order of the returned list
* `groupBy` - list of lambdas specifying grouping

