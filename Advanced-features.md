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
OBS: It does NOT update the entity in the database, it only sets the new values and keeps the old ones. You have to update the entity in the database using the return object of this method. This method also works when updating relationships. If the relationship is a OneToMany or ManyToMany you have to specify the id of the related entities you want to update so that it can know to which of the related entities it should set which values. The map as JSON to update a sub category would look something like this:
```json
    {
        "name": "newSubCategoryName",
        "category": {
            "name" "newCategoryName"
        },
        "products": [
            {
                "id": 1,
                "name": "product1NewName"
            },
                        {
                "id": 2,
                "name": "product2NewName"
            }
        ]
    }
```
OBS: Currently this method does NOT add or remove items from OneToMany and ManyToMany relationships.
## Diff
The ReflectionUtils class has two methods that can get the difference between two objects. 

The first one (getObjectDiff) gets the difference between two objects that not necessarily are entities, but it can't identify differences in the properties of nested objects in a nested list. Also, if you use it in an object that has a child object that has property that references the parent object you will get into an infinite loop.

The second one (getEntityDiff) gets the difference between to objects that MUST be entities, but it can be able to identify differences in the properties of nested objects in a nested list. However, in order to avoid getting into an infinite loop, it only accesses properties serialized by jackson. This means that if a property is annotated with JsonIgnore or JsonProperty(access = WRITE_ONLY), for example, it will be ignore by this method. Also, this methods treats java.util.Date, java.sql.Date and java.sql.Timestamp instances as Long.

These methods are usefull for example if you want to get the difference between a new entity and it current one before it gets updated. For example let's suppose you want to update a sub category but want to check the differences between the current one and the new one:
### Current one:
```json
{
    "name": "Sub cateogry 1",
    "description": "This is a sub category",
    "category": {
        "name": "Category 1",
        "description": "This is a category"
    },
    "products": [
        {
            "id": 1,
            "name": "Product 1",
            "price": 10.0
        },
        {
            "id": 2,
            "name": "Product 2",
            "price": 20.0
        }
    ]
}
```
### New one:
```json
{
    "name": "Sub cateogry 1",
    "description": "This is the sub category 1",
    "category": {
        "name": "Category 1",
        "description": "This is the category 1"
    },
    "products": [
        {
            "id": 1,
            "name": "Product 1",
            "price": 15.0
        },
        {
            "id": 3,
            "name": "Product 3",
            "price": 30.0
        }
    ]
}
```
If you pass these two objects to the getEntityDiff method like this:
```java
System.out.println(ReflectionUtils.getEntityDiff(currentEntity, newEntity);
```
It would return an object of class MapDiff that if converted to JSON would have the following properties:
```json
{
    "oldMap": {
        "description": "This is a sub category",
        "category": {
            "description": "This is a category"
        },
        "products": [
            {
                "id": 1,
                "price": 10.0
            },
            {
                "id": 2,
                "name": "Product 2",
                "price": 20.0
            }
        ]
    },
    "newMap": {
        "description": "This is the sub category 1",
        "category": {
            "description": "This is the category 1"
        },
        "products": [
            {
                "id": 1,
                "price": 15.0
            },
            {
                "id": 3,
                "name": "Product 3",
                "price": 30.0
            }
        ]
    },
    "hasDiff": true
}
```
Notice that it contains two properties, oldMap and newMap, that contain only the properties that are different and their values. If one of them contains an object in an array that the other one does not (like product 2 and product 3 above), the resulted json will contain the entire object. In case of OneToMany and ManyToMany relationships it always shows the primary key of the items in the array so that you can identify which entity each object refers to.

Previous:
https://github.com/teorema-community/regen/wiki/Projections

Next:
https://github.com/teorema-community/regen/wiki/Functions-and-Having
