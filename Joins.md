# Joins
Joins are pretty simple with regen's condition. You just have to separate te field by dot (".") and regen will take care of joining the relationships. Let's suppose your product has a relationship with category (OBS: We know that in a real world database there would probably be another table in the middle of the relationship, but we are ignoring this to simplify things). And you want to search by the name of the category. To do this with regen simple set the field property as:
```json
    {
        "field": "category.name"
    }
```
You can have as many joins in the same fields as you need.
## Join Types
By default, regen joins the entities using inner join. If you need to use a different type of join simply pass the join type in the joinType property of the condition. The available values are LEFT, INNER (default) and RIGHT. Let's suppose you want to do the previous search but want to use the left join. You can do it like this:
```json
    {
        "field": "category.name",
        "joinType": "LEFT"
    }
```
## Different joins in the same condition's field
Let's suppose your product has a subCategory field, it's subCategory field has a category field and you want to use a inner join between product and subCategory but want to use an left join on the join between subCategory and category. To do this with regen's condition you need to use the condition's fieldJoins property. It is an array of objects, and each object has the following properties: sourceField, field and type. Type is the type of the join (LEFT, INNER or RIGHT), sourceField is the source of the join statement and field is the target. If the source of the join is the entity you are searching simply ignore it or set it to null. In this example, the raw SQL of the joins would be something like this:
```sql
    select * from products p
    inner join sub_categories sc on p.sub_category_id = sc.id
    left join categories c on sc.category_id = c.id
```
the equivalent condition model as JSON would be something like this:
```json
    {
        "field": "subCategory.category.name",
        "fieldJoins": [
            {
                "sourceField": null,
                "field": "subCategory",
                "type": "INNER"
            },
            {
                "sourceField": "subCategory",
                "field": "category",
                "type": "LEFT"
            }
        ]
    }
```
Or programmatically:
```java
    Condition condition = new Condition(new Condition("subCategory.category.name"));
    condition.addFieldJoin(null, "subCategory", JoinType.INNER); // Or just condition.addFieldJoin("subCategory");
    condition.addFieldJoin("subCategory", "category", JoinType.LEFT);
```
Since the default value of "sourceField" is null and the default value of "type" is INNER you can omit both properties in the first fieldJoin object.
## Join grouping
By default, regen uses the same join instance for every field union you do. Let's say you have two conditions that join the same entities:
```json
    {
        "conditions": [
            {
                "field": "subCategory.field1"
            },
            {
                "field": "subCategory.field2"
            }
        ]
    }
```
Regen will use the same join instance on both fields. If for some reason you want it to use different instances for one join's condition you can do it by setting an alias do the join between the source and the destination field:
```json
    {
        "conditions": [
            {
                "field": "subCategory.field1",
                "fieldJoins": [
                    {
                        "sourceField": null,
                        "field": "subCategory",
                        "type": "INNER",
                        "alias": "myJoinAlias"
                    }
                ]
            },
            {
                "field": "subCategory.field2"
            }
        ]
    }
```
If you need to group some joins in the same instance and some not you can. Let's say you have 3 conditions and you want to group the first and the second but do not want them to group with the third one. You can do it by setting the same alias to condition 1 and 2:
```json
    {
        "conditions": [
            {
                "field": "subCategory.field1",
                "fieldJoins": [
                    {
                        "sourceField": null,
                        "field": "subCategory",
                        "type": "INNER",
                        "alias": "myJoinAlias"
                    }
                ]
            },
            {
                "field": "subCategory.field2",
                "fieldJoins": [
                    {
                        "sourceField": null,
                        "field": "subCategory",
                        "type": "INNER",
                        "alias": "myJoinAlias"
                    }
                ]
            },
            {
                "field": "subCategory.field3"
            }
        ]
    }
```
OBS: Please note that those aliases are NOT transfered to the final SQL. They are used internally by regen to group the joins.

Previous:
https://github.com/teorema-community/regen/wiki/Combining-conditions

Next:
https://github.com/teorema-community/regen/wiki/Group-by-and-distinct