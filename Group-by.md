# Group by
If you are familiar with relational databases you probably know that when you join a one to many relationship (or many to many) you will get repeated values of the left side of the join for each register of the right side of the relationship. By default, this also happens with regen. Let's take our previous use case as example. Let's suppose you want to search for the categories by the product name. You could simply do it like this:
```json
    {
        "field": "product.name"
    }
```
Let's suppose you have a category called "Food" and it has two products. If you do the previous search, it will work, but 2 repeated category objects would be returned for your "Food" category because you are joining it with products and it has 2 products. One way of solving this is grouping by the id of the left side of the join, in this case, the category's id. If you need to use the group by statement in your search you can simply do it using the groupBy property of the condition. It is an array of strings because, in SQL and in Regen, you can group by more than one property. The above example grouped by the product's id would be something like this in regen:
```json
    {
        "field": "product.name",
        "groupBy": ["id"]
    }
```

Previous:
https://github.com/teorema-community/regen/wiki/Joins

Next:
https://github.com/teorema-community/regen/wiki/Order-by