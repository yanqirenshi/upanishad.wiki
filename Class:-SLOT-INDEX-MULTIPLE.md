[[Package: UPANISHAD.INDEX]]

# Class Precedence List

[[Class: SLOT-INDEX]]

## Slots

| slot               | type       | accessor       | reader | initarg         |
|--------------------|------------|----------------|--------|-----------------|
| __value->objects__ | hash table | value->objects | ---    | :value->objects |

### value-ht (value->objects)

こんな感じの構成。

```
+-------------------------------------------------------+
| value->objects (hash-table)                           |
|=======================================================|
| slot value | hash table                               |
|------------|------------------------------------------|
| value 1    | +---------------------------+            |
|            | | %id->objects (hash-table) |            |
|            | |===========================|            |
|            | | %id | object              |            |
|            | |-----|---------------------|            |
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

### 初期値

`(make-hash-table :test 'equalp)`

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
