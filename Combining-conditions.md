# Combining conditions
Let's suppose you want to get the ice cream products that entered the warehouse this year. In SQL you would have to combine two conditions. By how can you do this with the Condition class if the GenericSpecification class receives just one condition? The Condition class has a conditions property, which is a list of other conditions. If you need to pass more than one condition just leave the root condition's field blank and pass the conditions in the root condition conditions property:
```json
    {
        "conditions": [
            {
                "field": "name",
                "conditionalOperator": "LIKE",
                "value": "Ice cream"
            },
            {
                "field": "entryDate",
                "conditionalOperator": "GREATER_THAN_OR_EQUAL_TO",
                "value": "2019-01-01T00:00:00.000Z"
            }
        ]
    }
```
Or programmatically:
```java
    Condition rootCondition = new Condition();
    
    Condition firstSubCondition = new Condition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    Condition secondSubCondition = new Condition(
        "entryDate", 
        ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, 
        new Date()
    );
    
    rootCondition.getConditions().add(firstSubCondition);
    rootCondition.getConditions().add(secondSubCondition);
```
There is a shorter way of doing this. Using condition's method addCondition that can receive a condition instance or it's constructor arguments:
```java
    Condition rootCondition = new Condition();
    rootCondition.addCondition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    rootCondition.addCondition(
        "entryDate", 
        ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, 
        new Date()
    );
```
And, if you want, there is a even shorter way of doing this. The addCondition method can receive any number of conditions instances and every Condition constructor can receive any number of condition instances as the last argument. So you can also do it like this:
```java
    Condition rootCondition = new Condition(
        new Condition("name", ConditionalOperator.LIKE, "Ice cream"), 
        new Condition(
            "entryDate", 
            ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, 
            new Date()
        ), 
    );
```
## LogicalOperators
Now let's suppose you want to search the products with the name "Ice cream" and the ones with no name. Since we're talking about two conditions with the same field, the previous example won't return any record. Because it will create a query with the AND operator. In this case we need to use the OR operator. The Condition class has a logicalOperator property that indicates which logical operator to use when grouping it's sub conditions (the default value is AND). This is how you should use the OR operator:
```json
    {
        "logicalOperator": "OR",
        "conditions": [
            {
                "field": "name",
                "conditionalOperator": "LIKE",
                "value": "Ice cream"
            },
            {
                "field": "name",
                "conditionalOperator": "IS_NULL"
            }
        ]
    }
```
Or programmatically:
```java
    Condition rootCondition = new Condition();
    rootCondition.setLogicalOperator(LogicalOperator.OR);
    rootCondition.addCondition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    rootCondition.addCondition("name", ConditionalOperator.IS_NULL);
```
You can also pass the logicalOperator in the constructor of the Condition. Like this:
```java
    Condition rootCondition = new Condition(LogicalOperator.OR);
```
Or the short version:
```java
    Condition rootCondition = new Condition(
        LogicalOperator.OR, 
        new Condition("name", ConditionalOperator.LIKE, "Ice cream"), 
        new Condition("name", ConditionalOperator.IS_NULL)
    );
```
This tells regen to group the root condition's sub conditions by the OR operator.
## Combining logical operators
Let's suppose you want to search the products by their entryDate and their name but for some reason you also want to show the products without name. This would result in the following SQL:
```sql
    ... where p.entry_date >= '2019-01-01 00:00:00' and p.name like '%Ice cream%' or p.name is null
```
If you try to execute this SQL you won't have success. Because when we combine different logical operators in SQL, and in any other language, we have two group one side of the conditions. In our case we will group the right side like this:
```sql
    ... where p.entry_date >= '2019-01-01 00:00:00' and (p.name like '%Ice cream%' or p.name is null)
```
In regen's Condition you also have two group conditions when combining different logical operators. But how to do that? Let's start with the first condition. Since we have more than one condition we cannot put it in the root condition. We have to put it in the root condition's sub conditions:
```json
    {
        "conditions": [
            {
                "field": "entryDate",
                "conditionalOperator": "GREATER_THAN_OR_EQUAL_TO",
                "value": "2019-01-01T00:00:00.000Z"
            }
        ]
    }
```
Ok, now how can we pass those two other conditions? We simply group them in a parent condition and indicate the logical operator that separates them in their parent condition (OBS: Since the default value of logicalOperator is AND we could omit it in this case):
```json
    {
        "logicalOperator": "AND",
        "conditions": [
            {
                "field": "entryDate",
                "conditionalOperator": "GREATER_THAN_OR_EQUAL_TO",
                "value": "2019-01-01T00:00:00.000Z"
            },
            {
            }
        ]
    }
```
The second condition represents the parenthesis in our SQL. And were do we put the two conditions? inside the conditions property of the root condition's second sub condition. We also have to indicate the logical operator that will separate these two conditions (in this case "OR"):
```json
    {
        "logicalOperator": "AND",
        "conditions": [
            {
                "field": "entryDate",
                "conditionalOperator": "GREATER_THAN_OR_EQUAL_TO",
                "value": "2019-01-01T00:00:00.000Z"
            },
            {
                "logicalOperator": "OR",
                "conditions": [
                    {
                        "field": "name",
                        "conditionalOperator": "LIKE",
                        "value": "Ice cream"
                    },
                    {
                        "field": "name",
                        "conditionalOperator": "IS_NULL"
                    }
                ]
            }
        ]
    }
```
Or programmatically:
```java
    Condition rootCondition = new Condition(LogicalOperator.AND);
    rootCondition.addCondition(
        "entryDate", ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, "2019-01-01T00:00:00.000Z"
    );
    
    Condition secondSubCondition = new Condition(LogicalOperator.OR);
    secondSubCondition.addCondition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    secondSubCondition.addCondition("name", ConditionalOperator.IS_NULL);

    rootCondition.addCondition(secondSubCondition);
```
Or the short version:
```java
    Condition rootCondition = new Condition(
        new Condition("entryDate", ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, "2019-01-01T00:00:00.000Z"), 
        new Condition(
            LogicalOperator.OR,
            new Condition("name", ConditionalOperator.LIKE, "Ice cream"),
            new Condition("name", ConditionalOperator.IS_NULL)
        )
    );
```
You can use as many levels of sub conditions as your database supports.

## Access control
You liked the option to receive the Condition as JSON from client-side but are afraid that they try to search for something they are not allowed? One way of solving this is creating a parent condition and add the condition received from the client-side to that condition. This way your parent condition will always have a higher priority. Let's suppose your products and your users both have a warehouseId and you don't want a user to be able to see the products from other warehouses but still want the client-side to be able to search for whatever it wants. You could do it like this:
```java
    Condition parentCondition = new Condition(LogicalOperator.AND); 
    // You could also just call the constructor with no arguments since AND is the default logical operator
    parentCondition.addCondition("warehouseId", usersWarehouseId);
    parentCondition.addCondition(conditionInstanceReceivedFromClientSide);
```
Or the short version:
```java
    Condition parentCondition = new Condition(
        new Condition("warehouseId", usersWarehouseId), 
        conditionInstanceReceivedFromClientSide
    );
```

Previous:
https://github.com/teorema-community/regen/wiki/How-to-use-the-Condition-class

Next:
https://github.com/teorema-community/regen/wiki/Joins