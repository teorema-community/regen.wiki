# Functions

## Functions in where and having
You can use some sql functions for filtering in the condition:
```json
    {
        "field": "upper(situation)",
        "value": "A"
    }
```
and also in the having property:
```json
    {
        "having": {
            "field": "sum(entries)",
            "conditionalOperator": "LESS_THAN_OR_EQUAL_TO",
            "expressionValue": "sum(exits)",
            "joinType": "LEFT"
        }
    }
```
OBS: The having property needs to be in the root condition  
These are the currently available functions:  
abs, avg, count, countDistinct, diff, lower, max, min, mod, neg, prod, quot, sqrt, sum, substring, trim, upper

## Functions in projections
When using projections you can also use functions:
```json
    {
        "select": [
            "count(id) as count"
        ]
    }
```
OBS: The alias is optional  

## Combining Functions  
You can even combine functions:
```json
    {
        "select": [
            "quot(sum(someField), sum(otherField))"
        ]
    }
```
or
```json
    {
        "having": {
            {
                "field": "diff(sum(entries), sum(exits))",
                "conditionalOperator": "IS_NULL",
                "joinType": "LEFT"
            }
        }
    }
```

Previous:
https://github.com/teorema-community/regen/wiki/Advanced-features