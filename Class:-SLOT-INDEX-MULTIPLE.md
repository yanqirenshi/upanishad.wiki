[[Package: UPANISHAD.INDEX]]

# Class Precedence List

[[Class: SLOT-INDEX]]

## Slots

| slot               | accessor       | initarg         | initform                        |
|--------------------|----------------|-----------------|---------------------------------|
| __value->objects__ | value->objects | :value->objects | (make-hash-table :test 'equalp) |

### value-ht (value->objects)

こんな感じの構成。

```
+-------------------------------------------------------+
| value->objects (hash-table)                           |
|=======================================================|
| slot value | hash table                               |
|------------+------------------------------------------|
| value 1    | +---------------------------+            |
|            | | %id->objects (hash-table) |            |
|            | |===========================|            |
|            | | %id | object              |            |
|            | |-----+---------------------|            |
|            | |   1 | Object Instance 1   |            |
|            | |   2 | Object Instance 2   |            |
|            | |   3 | Object Instance 3   |            |
|            | |   : |        :            |            |
|            | +---------------------------+            |
|------------|------------------------------------------|
| value 2    | hash table 2                             |
| value 3    | hash table 3                             |
|   :        |      :                                   |
+-------------------------------------------------------+
```


## Operators

| name    | args | values | type |
|---------|------|--------|------|
| __???__ | ???  | ???    | ???  |
| __???__ | ???  | ???    | ???  |
| __???__ | ???  | ???    | ???  |

## Description

???

## See Also

- [[Classes]]
- [[Class: SLOT INDEX]]
