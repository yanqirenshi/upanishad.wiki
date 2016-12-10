package: upanishad.index

# Class Precedence List

[[Class: slot-index]]

## Slots

| slot              | accessor      | initarg        | initform                        |
|-------------------|---------------|----------------|---------------------------------|
| __contents__      | contents      | :contents      | (make-hash-table :test 'equalp) |
| __value->object__ | value->object | :value->object | (make-hash-table :test 'equalp) |

### contents
- key: slot value
- value: meme

こんな感じ。

```
+------------hash-table--+
| slot value | object    |
|============+===========|
| value 1    | object 1  |
| value 2    | object 2  |
| value 3    | object 3  |
|   :        |      :    |
|   :        |      :    |
+------------------------+
```

### value->object
これは利用していないな。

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
