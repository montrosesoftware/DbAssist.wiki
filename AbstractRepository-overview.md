## Concept

The generic AbstractRepository class provides implementation of methods used to get whole entity, single attributes or group of attributes. It allows us to add conditions and fetch callbacks on the query. 

We can present the setup with the example of the entity class `User.java`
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

### `findAttributes`