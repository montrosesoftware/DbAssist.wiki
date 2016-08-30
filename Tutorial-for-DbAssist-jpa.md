## Usage of DbAssist-jpa classes

### TODO rest

### Building complex conditions on query

To add a single condition you have to create a new ConditionsBuilder instance, and use it to apply the a HierarchyCondition returned by one of the following methods (similar to ones in JPA’s CriteriaBuilder):

* equal
* greaterThan
* greaterThanOrEqualTo
* lessThan
* lessThanOrEqualTo
* in
* notIn
* like
* notLike
* isNull
* isNotNull

For example, to get a list of users on condition that the value of its field id is less than 15, you can use the following lines:

```java
ConditionsBuilder cb = new ConditionsBuilder();
HierarchyCondition hc = cb.lessThan("id", 15);
cb.apply(hc);
List<User> users = uRepo.find(cb);
```

The code will construct the following query:

```sql
... WHERE user.id < 15
```

The key thing to remember is that whenever we call the ConditionsBuilder’s method such as lessThan(), we do not add the condition to the list of conditions. We have to do it by calling method `ConditionsBuilder.apply(hierarchyCondition)`. The `hierarchyCondition` can be a result of complex `and` and `or` combinations of conditions. The following code shows usage of `and` method.

```java
ConditionsBuilder cb = new ConditionsBuilder();
HierarchyCondition c1 = cb.lessThan("id", 15);
HierarchyCondition c2 = cb.equal("name", 'Mont');
cb.apply(and(c1, c2));
List<User> users = uRepo.find(cb);
```

Result:
```sql
... WHERE user.id < 15 AND user.name = 'Mont'
```

As mentioned before, there is a way to combine many conditions in more complex expression using logical AND and OR operators, which are a part of ConditionsBuilder API.

```java
ConditionsBuilder cb = new ConditionsBuilder();

//prepare conditions
HierarchyCondition c1 = cb.lessThan("id", 15);
HierarchyCondition c2 = cb.equal("name", 'Mont');
...
HierarchyCondition c5 = ...

//construct logical expression
HierarchyCondition hc = or(
        and(c1, c2),
        or(c3, and(c4, c5))
);
cb.apply(hc);

List<User> users = uRepo.find(cb);
```

Result:
```sql
WHERE (c1 AND c2) OR c3 OR (c4 AND c5)
```
