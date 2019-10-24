## Conditional operators
Now let's say you want to search for 'Ice cream' but you also want the product with the name 'Strawberry ice cream' to show up. In SQL you would do this with LIKE. But how can you do that with regen's Condition? The Condition class has a conditionalOperator property that, as the name suggest, indicates which conditional operator it will use when comparing the field and the value. The default value is EQUALS. To do the previous search but with the like operator simply set it's value like this:
```json
    {
        "field": "name",
        "conditionalOperator": "LIKE",
        "value": "Ice cream"
    }
```
Or programmatically:
```java
    Condition condition = new Condition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
```
The conditionalOperator field is an enum with the following options available:
* EQUALS
* NOT_EQUALS
* GREATER_THAN
* LESS_THAN
* GREATER_THAN_OR_EQUAL_TO
* LESS_THAN_OR_EQUAL_TO
* LIKE
* LIKE_START
* LIKE_END
* CUSTOM_LIKE
* IS_NULL
* IS_NOT_NULL
* BETWEEN
* IN

If you are familiar with SQL the first 6 are self explainable and can receive any type of value. The other ones are described next:
### LIKE, LIKE_START, LIKE_END and CUSTOM_LIKE
The LIKE, LIKE_START, LIKE_END and CUSTOM_LIKE operators need to receive strings. If you use the LIKE operator, as the previous example, you do not have to pass the % at the start and the end of the string. If you want to search with like operator at the start of the field use LIKE_START. If you want to search with the like operator at the end of the field use LIKE_END. If you want to use some like operator, such as the "_" operator, use CUSTOM_LIKE. It will use exactly what you passed as value and will not concatenate any operator.
#### Example:
```json
    {
        "field": "name",
        "conditionalOperator": "LIKE_START",
        "value": "Strawberry"
    }
```
Or
```json
    {
        "field": "name",
        "conditionalOperator": "LIKE_END",
        "value": "cream"
    }
```
Or
```json
    {
        "field": "name",
        "conditionalOperator": "CUSTOM_LIKE",
        "value": "_ce"
    }
```
### IS_NULL and IS_NOT_NULL
The IS_NULL and IS_NOT_NULL operators with be used even if you don't specify a value for the condition. If you specify a value using these two operators, the value will just be ignored.
#### Example:
```json
    {
        "field": "name",
        "conditionalOperator": "IS_NULL"
    }
```
### BETWEEN and IN
The BETWEEN and IN operators need to receive a list (or an array if you're using JSON) or a string with the values separated by comma (",") as value. In case of the BETWEEN operator, the first value is the start value and the second is the end value.
#### Example:
```java
    Date startDate = new Date();
    Date endDate = new Date();
    Condition condition = new Condition(
        "entryDate", ConditionalOperator.BETWEEN, startDate, endDate
    );
```
Or as JSON:
```json
    {
        "field": "entryDate",
        "conditionalOperator": "BETWEEN",
        "value": [
            "2012-04-23T18:25:43.511Z",
            "2012-04-23T19:25:43.511Z"
        ]
    }
```
Or:
```json
    {
        "field": "entryDate",
        "conditionalOperator": "BETWEEN",
        "value": "2012-04-23T18:25:43.511Z, 2012-04-23T19:25:43.511Z"
    }
```
#### Example:
```java
    Condition condition = new Condition(
        "name", ConditionalOperator.IN, "Ice cream", "soda"
    );
```
Or as JSON:
```json
    {
        "field": "name",
        "conditionalOperator": "IN",
        "value": [
            "Ice cream", 
            "soda"
        ]
    }
```
Or:
```json
    {
        "field": "name",
        "conditionalOperator": "IN",
        "value": "Ice cream, soda"
    }
```
### NOT
The condition class has a "not" property that, if set to true, negates the condition. This is usefull when you need to negate an operator that does not have a corresponding opposite operator, like the IN operator for example.
#### Example:
```java
    Condition condition = new Condition(
        "name", ConditionalOperator.IN, "Ice cream", "soda"
    );
    condition.setNot(true);
```
Or as JSON:
```json
    {
        "field": "name",
        "conditionalOperator": "IN",
        "value": [
            "Ice cream", 
            "soda"
        ],
        "not": true
    }
```
Previous:
https://github.com/teorema-community/regen/wiki/How-to-use-the-Condition-class

Next:
https://github.com/teorema-community/regen/wiki/Combining-conditions