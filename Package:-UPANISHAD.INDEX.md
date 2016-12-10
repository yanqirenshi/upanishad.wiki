## Classes

| class                          | description |
|--------------------------------|-------------|
| [[Class: INDEX]]               |             |
| [[Class: SLOT INDEX]]          |             |
| [[Class: SLOT INDEX MULTIPLE]] |             |
| [[Class: SLOT INDEX UNIQUE]]   |             |

__Structure__

```
                    +---+
                    | t |
                    +---+
                      |
                  +-------+
                  | index |
                  |=======|
                  |-------|
                  +-------+
                      |
             +----------------+
             | slot-index     |
             |================|
             |a class-symbol  |
             |a slot-symbol   |
             |a object->value |
             |----------------|
             +----------------+
                      |
      +---------------o------------+
      |                            |
+-------------------+   +---------------------+
| slot-index-unique |   | slot-index-multiple |
|===================|   |=====================|
|a contents         |   |a contents           |
|a value->object    |   |a value->objects     |
|-------------------|   |---------------------|
+-------------------+   +---------------------+
```

## Generic Function

| type             | operator                            | description                                                  |
|------------------|-------------------------------------|--------------------------------------------------------------|
| Generic Function | __[get-index-key](#get-index-key)__ | インデックスにオブジェクトを追加する。                       |
| Generic Function | __[add-object](#add-object)__       | インデックスにオブジェクトを追加する。                       |
| Generic Function | __[add-objects](#add-objects)__     | インデックスにオブジェクトを追加する。                       |
| Generic Function | __[remove-object](#remove-object)__ | インデックスからオブジェクトを削除する。                     |
| Generic Function | __[change-object](#change-object)__ | オブジェクトの値を変更した時に、インデックスの値を変更する。 |

### get-index-key

|        | name  | description |
|--------|-------|-------------|
| args   | index |             |
| values | ???   |             |

### add-object

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |

### add-objects

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |

### remove-object

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |

### change-object

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |
