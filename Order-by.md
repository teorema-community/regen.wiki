# Order by
The condition class also has a orderBies property, it is an array of another class called OrderBy (OBS: we decided to use the name "orderBies" in order to avoid misunderstandings between the field and the OrderBy class). The OrderBy class has a direction property (that can be "AND" or "OR" and it's default value is "AND") and a condition property. You can use the condition's field property to order by a field:
```json
    {
        "orderBies": [
            {
                "direction": "ASC",
                "condition": {
                    "field": "name"
                }
            }
        ]
    }
```
We decided to use an object in the OrderBy class instead of just a string as the name of the field to support some complex order by situations. You can, for example, use a "cases" property inside the condition class to use a case statement inside your order by. Here is an example:
```json
    {
        "orderBies": [
            {
                "direction": "ASC",
                "condition": {
                    "cases": [{
                        "whenThens": [
                            {
                                "when": {
                                    "field": "name",
                                    "conditionalOperator": "LIKE_START",
                                    "value": "Ice"
                                },
                                "rawThen": 1
                            },
                            {
                                "when": {
                                    "field": "name",
                                    "conditionalOperator": "LIKE",
                                    "value": "Ice"
                                },
                                "rawThen": 2
                            },
                            {
                                "when": {
                                    "field": "name",
                                    "conditionalOperator": "LIKE_END",
                                    "value": "Ice"
                                },
                                "rawThen": 3
                            }
                        ],
                        "rawOtherwise": 4
                    }]
                }
            }
        ]
    }
```

Previous:
https://github.com/teorema-community/regen/wiki/Group-by-and-distinct

Next:
https://github.com/teorema-community/regen/wiki/Projections