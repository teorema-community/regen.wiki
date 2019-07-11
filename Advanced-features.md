# Advanced features
## Expresion value
if you want to compare two field you can do it by passing the name of your field in the expressionValue property of the condition class. Let's suppose you wan't to compare a "entries" field with a "exits" field. You could do it like this:
```json
    {
        "field": "entries",
        "conditionalOperator": "GREATER_THAN",
        "expressionValue": "exits"
    }
```
## Patch
Regen has a class called ReflectionUtils which has a bunch of useful methods that you can use to save code. One of them is the patch method. It can be used when you want to update only some field of an entity. It receives a map of the field that should be updated, the current entity and a clazz argument. The name of the fields that should be updated are the keys of the map and the values the map's values. Example:
```java
    YourModel yourEntityWithTheNewFields = ReflectionUtils.patch(
        yourMapWithTheNewFields, yourCurrentEntityLoadedFromDatabase, YourModel.class
    );
```
OBS: It does NOT update the entity in the database, it only sets the new values and keeps the old ones. This method also works when updating relationships. You just have to specify the id of the related entities you want to update. 

Previous:
https://github.com/teorema-community/regen/wiki/Projections
