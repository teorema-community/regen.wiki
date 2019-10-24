# How to use the Condition class
## Basic comparisons
The Condition class has two basic properties: field and value. Field is the name of the property inside the class you want to search as a string. And value is the value you want to search for. Let's suppose you have the following class:
```java
    @Entity
    public class Product {
        private String name;
        private Date entryDate;

        // Getters and setters
    }
```
Now let's suppose you want to search for the product with the name "Ice cream". This is how you would do it with regen:
```java
    Condition condition = new Condition();
    condition.setField("name");
    condition.setValue("Ice cream");
```
You can also just pass these arguments in the constructor:
```java
    Condition condition = new Condition("name", "Ice cream");
```
Or you can receive it as JSON from client-side:
```json
    {
        "field": "name",
        "value": "Ice cream"
    }
```
This would generate the following SQL:
```sql
    ... where p.name = 'Ice cream'
```
Next:
https://github.com/teorema-community/regen/wiki/Conditional-Operators