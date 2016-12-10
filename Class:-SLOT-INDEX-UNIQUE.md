[[Package: UPANISHAD.INDEX]]

# Class Precedence List

[[Class: slot-index]]

## Slots

| slot              | type       | accessor      | reader | initarg        |
|-------------------|------------|---------------|--------|----------------|
| __value->object__ | hash table | value->object | ---    | :value->object |

### value->object
値と meme の関係を管理している。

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

#### 初期値

`(make-hash-table :test 'equalp)`


## Operators

| type             | operator          | description                                                  |
|------------------|-------------------|--------------------------------------------------------------|
| Generic Function | __add-object__    | インデックスにオブジェクトを追加する。                       |
| Generic Function | __remove-object__ | インデックスからオブジェクトを削除する。                     |
| Function         | __change-object__ | オブジェクトの値を変更した時に、インデックスの値を変更する。 |

### add-object

|       | name  | type                         | description |
|-------+-------+------------------------------+-------------|
| args  | index | [[Class: SLOT-INDEX-UNIQUE]] |             |
|       | meme  | [[Class: MEME]]              |             |
| value | index | [[Class: SLOT-INDEX-UNIQUE]] |             |

### remove-object

|       | name  | type                         | description |
|-------+-------+------------------------------+-------------|
| args  | index | [[Class: SLOT-INDEX-UNIQUE]] |             |
|       | meme  | [[Class: MEME]]              |             |
| value | index | [[Class: SLOT-INDEX-UNIQUE]] |             |

### change-object

|       | name  | type                         | description |
|-------+-------+------------------------------+-------------|
| args  | index | [[Class: SLOT-INDEX-UNIQUE]] |             |
|       | meme  | [[Class: MEME]]              |             |
| value | index | [[Class: SLOT-INDEX-UNIQUE]] |             |

## Description

???

## See Also

- [[Classes]]
- [[Class: SLOT INDEX]]
