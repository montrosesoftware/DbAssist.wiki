## Grouping and setting order 

DbAssist provides support for adding `GROUP BY` and `ORDER BY` keywords to the SQL query. Following examples show explanatory use cases.

### Group By

First let's save example users data into DB:

```java
saveUsersData(uRepo, new ArrayList<User>() {{
    add(new User(1, "Mont", ExampleDate, 14.5, "worker"));
    add(new User(2, "Mont", ExampleDate, 10.1, "worker"));
    add(new User(3, "Rose", ExampleDate, 1.5, "worker"));
    add(new User(4, "Rose", ExampleDate, 111.5, "boss"));
}});
```

Now we have to create a `SelectionList`, which keeps information about which aggregate functions to calculate when grouping is applied.

```java
AbstractRepository.SelectionList<User> selectionList = (builder, root) -> Arrays.asList(
        builder.sum(root.get("salary")),
        builder.avg(root.get("salary")),
        builder.count(root.get("id"))
);
```

We specify grouping with a list of lambdas, as shown below. Here we are using only one `Group By` statement, so we are passing a list containing only one lambda.

```java
AbstractRepository.GroupBy<User> groupBy = (root) -> Arrays.asList(
        root.get("category")
);
```

Finally, let's add a condition so that we get the results for only "worker" category.

```java
ConditionsBuilder conditions = new ConditionsBuilder();
HierarchyCondition hc = conditions.equal("category", "worker");
conditions.apply(hc);

List<Tuple> results = uRepo.findAttributes(selectionList, conditions, null, null, groupBy);
Tuple groupWorkersResults = results.get(0);

Double sumSalaryWorkers = (Double) groupWorkersResults.get(0);
Double avgSalaryWorkers = (Double) groupWorkersResults.get(1);
Long numWorkers = (Long) groupWorkersResults.get(2);
```

We are using here a method `findAttributes(...)`, which instead of returning the whole entity, gives us a list of tuples containing the values specified inside `SelectionList`.

Result:
```sql
SELECT
 SUM(users.salary)
 AVG(users.salary)
 COUNT(users.id)
FROM users
WHERE users.category = 'worker'
GROUP BY users.category
```

### Order By

We specify the sorting keywords by using `OrderBy` class, which allows us to specify the sorting order by attributes from multiple entities. In order to add the ascending or descending order, we use either `asc` or `desc` methods. These methods accept the ConditionsBuilder (corresponding to the entity, from which the attribute comes from) and a String - name of the attribute from this entity.

The sequence of calling the methods matters; the keywords appear in the generated SQL query in the same order.
```java
//joins
ConditionsBuilder rootBuilder = new ConditionsBuilder();
ConditionsBuilder builderCerts = rootBuilder.join("certificates", JoinType.LEFT);

//sorting
OrderBy orderBy = new OrderBy();
orderBy
        .asc(rootBuilder, "name")
        .desc(rootBuilder, "id")
        .asc(builderCerts, "id")
        .desc(rootBuilder, "createdAt");

List<User> results = uRepo.find(rootBuilder, orderBy);
```
Result:
```sql
SELECT * FROM users
ORDER BY 
users.name ASC, 
users.id DESC, 
certificates.id ASC, 
users.createdAt DESC
```

