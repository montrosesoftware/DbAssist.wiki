### Building complex conditions on query

To add a single condition you have to create a new ConditionsBuilder instance, and use it to apply the a Condition returned by one of the following methods (similar to ones in JPA’s CriteriaBuilder):

* `equal`
* `greaterThan`
* `greaterThanOrEqualTo`
* `lessThan`
* `lessThanOrEqualTo`
* `in`
* `notIn`
* `like`
* `notLike`
* `isNull`
* `isNotNull`

There are also additional helper methods used to create more complex conditions:
* `and`
* `or`
* `inRangeCondition`
* `inRangeExclusiveCondition`

For example, to get a list of users on condition that the value of its field id is less than 15, you can use the following lines:

```java
ConditionsBuilder cb = new ConditionsBuilder();
Condition hc = cb.lessThan("id", 15);
cb.apply(hc);
List<User> users = uRepo.find(cb);
```

The code will construct the following query:

```sql
... WHERE user.id < 15
```

The key thing to remember is that whenever we call the ConditionsBuilder’s method such as lessThan(), we do not add the condition to the list of conditions. We have to do it by calling method `ConditionsBuilder.apply(Condition)`. The `Condition` can be a result of complex `and` and `or` combinations of conditions. The following code shows usage of `and` method.

```java
ConditionsBuilder cb = new ConditionsBuilder();
Condition c1 = cb.lessThan("id", 15);
Condition c2 = cb.equal("name", 'Mont');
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
Condition c1 = cb.lessThan("id", 15);
Condition c2 = cb.equal("name", 'Mont');
...
Condition c5 = ...

//construct logical expression
Condition hc = or(
        and(c1, c2),
        or(c3, and(c4, c5))
);
cb.apply(hc);

List<User> users = uRepo.find(cb);
```

Result:
```sql
... WHERE (c1 AND c2) OR c3 OR (c4 AND c5)
```

### Building complex conditions on JOIN query

If we want to create a query with conditions on different entities, we first need to join proper entities using ConditionsBuilder API (similarly as in JPA):

```java
ConditionsBuilder builderUsers = new ConditionsBuilder();
ConditionsBuilder builderCerts = builderUsers.join("certificates", JoinType.LEFT);
```

Then we introduce conditions, remembering that we have to call the builder corresponding to the entity, we want to put the condition on:

```java
//create conditions
Condition cUserId = builderUsers.lessThan("id", 15);
Condition cCertName = builderCerts.equal("name", "Java Cert");

Condition hc = or(cUserId, cCertName);

builderUsers.apply(hc);
List<User> users = uRepo.find(builderUsers);
```

Result:
```sql
... WHERE user.id < 15 OR certificate.name = 'Java Cert'
```

It is possible to chain multiple joins, and add conditions on each entity separately, as shown below:

```java
//handle joins for entities chain: User - Certificate - Provider - Country
ConditionsBuilder cb = new ConditionsBuilder();
ConditionsBuilder builderCerts = cb.join("certificates", JoinType.LEFT);
ConditionsBuilder builderProvider = builderCerts.join("provider", JoinType.LEFT);
ConditionsBuilder builderCountry = builderProvider.join("country", JoinType.LEFT);

//create conditions
Condition conUserIdGreaterThanOrEqual = cb.greaterThanOrEqualTo("id", 0);
Condition conUserIdLessThan = cb.lessThan("id", 15);
Condition conCertIdLessThan = builderCerts.lessThan("id", 5);
Condition conCertIdGreaterThanOrEqual = builderCerts.greaterThanOrEqualTo("id", 0);
Condition conProvName = builderProvider.equal("name", "Provider 1");
Condition conCountryName = builderCountry.equal("name", "USA");

//create complex logical expression
Condition hc = or(
        and(conUserIdGreaterThanOrEqual, conUserIdLessThan),
        or(
                and(conCertIdGreaterThanOrEqual, conCertIdLessThan),
                or(conProvName, conCountryName)
        )
);

//apply hierarchy of conditions on root ConditionsBuilder, cb
cb.apply(hc);
List<User> users = uRepo.find(cb);
```

It is important to remember that when creating complex logical expression using static .or(...) and .and(...) methods, they are not instantly applied on the root `ConditionsBuilder`. By root builder, we mean the one, which will be the argument passed to the repository's `find(...)` method. The library is handling it in a deferred manner, so that we can first prepare the desired logical hierarchy of conditions and then, once we want to actually use them, we call the `apply` method on the root `ConditionsBuilder`.
It is also worth mentioning that the individual conditions (leafs) keep track of the entities they belong to by themselves, so we do not have to worry about it.

Result:
```sql
... WHERE (user.id >= 0 AND user.id >= 15) OR (certificate.id >= 0 AND certificate.id < 5) OR provider.name = 'Provider 1' OR country.name = 'USA'
```
