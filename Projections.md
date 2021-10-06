# Projections
Regen also supports projections, which is choosing fields you want your query to return. Let's suppose your product has dozens of fields and some of them are relationships with other entities. If you return these products as they are in your index method it would do a lot of joins and bring a lot of fields that maybe you don't need in you index method. One way of solving this is using Jackson annotations such as JsonIgnore as JsonProperty. But let's suppose that now you need these field in your show method. There are still some ways of solving these like creating two different classes, one for each method, and copy the entity properties to them or even programmatically. But both options will take you some code to solve it and may be difficult to maintain as your application grows. Luckily, regen has a simple way of solving it. It has a class called SelectAndWhere which has two properties: where (which is a condition) and select (which is an array of strings with the name of the fields you want to select). Here is an example of this model as JSON:
```json
    {
        "select": [
            "id", "name"
        ],
        "where": {
            "field": "name",
            "value": "Ice cream"
        }
    }
```
You can even join entities like in the "field" property of the condition class:
```json
    {
        "select": [
            "id", "name", "category.name"
        ],
        "where": {
            "field": "name",
            "value": "Ice cream"
        }
    }
```
If you want to use just the select property and do not filter by anything you can:
```json
    {
        "select": [
            "id", "name", "category.name"
        ]
    }
```
However, you cannot use these model in your default repository. You have to use regen's GenericProjectionRepository. The first step is autowiring it:
```java
    @Autowired
    private GenericProjectionRepository<YourModel> genericProjectionRepository;
```
If you just do this spring will throw an error because it won't find an implementation of GenericProjectionRepository. To solve this you have to specify the package where spring should search for external implementations. You can do it by simply adding a ComponentScan annotation on any of your configuration classes specifying regen's br.inf.teorema.regen.repository.impl package:
```java
    @ComponentScan("br.inf.teorema.regen.repository.impl")
```
Example of a configuration class:
```java
    @ComponentScan("br.inf.teorema.regen.repository.impl")
    @Configuration
    public class RegenConfig {
    }
```
After that simply call any of ConditionMediator's class selectAndWhere methods, like the findAllBySelectAndWhere for example:
```java
    List<YourModel> yourList = new ConditionMediator().findAllBySelectAndWhere(
        selectAndWhereInstance, genericProjectionRepository, YourModel.class
    );
```
## Functions
When using projections you can also use functions:
```json
    {
        "select": [
            "count(id) as count"
        ]
    }
```
OBS: The alias is optional  
These are the currently available functions:  
abs, avg, count, count_disctint, diff, lower, max, min, mod, neg, prod, quot, sqrt, sum, substring, trim, upper  
You can even combine functions:
```json
    {
        "select": [
            "quot(sum(someField), sum(otherField))"
        ]
    }
```

**WARNING**
1) Currently this feature does NOT work with OneToMany and ManyToMany relationships.  
2) Spring's pageable's sort also does NOT work with this feature. If you need to sort while using this feature please use the condition's orderBies property: https://github.com/teorema-community/regen/wiki/Order-by

Previous:
https://github.com/teorema-community/regen/wiki/Order-by

Next:
https://github.com/teorema-community/regen/wiki/Advanced-features