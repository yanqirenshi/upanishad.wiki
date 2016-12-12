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

| type             | operator                            | description                                                      |
|------------------|-------------------------------------|------------------------------------------------------------------|
| Generic Function | __[get-index-key](#get-index-key)__ | インデックスにオブジェクトを追加する。                           |
| Generic Function | __[get-at-value](#get-at-value)__   | 値からオブジェクトを返す。                                       |
| Generic Function | __[add-object](#add-object)__       | インデックスにオブジェクトを追加する。                           |
| Generic Function | __[add-objects](#add-objects)__     | インデックスにオブジェクトを追加する。                           |
| Generic Function | __[remove-object](#remove-object)__ | インデックスからオブジェクトを削除する。                         |
| Generic Function | __[change-object](#change-object)__ | オブジェクトの値を変更した時に、<br>インデックスの値を変更する。 |

### get-index-key

インデックスにオブジェクトを追加する。

#### syntax

get-index-key __index__ => __class-symbol slot-symbol__

#### args

| name  | type       | description        |
|-------|------------|--------------------|
| index | slot-index | 対象のインデックス |

#### values

__class-symbol__

class: slot-index の slot-symbol。

__slot-symbol__

class: slot-index の slot-symbol。

### get-at-value

インデックスから値に紐づいたオブジェクトを返す。

#### syntax

get-at-value __index value__ => __meme|memes__

#### args

| name  | type  | description                  |
|-------|-------|------------------------------|
| index | index | value で検索するインデックス |
| value | ---   | インデックスに登録している値 |

#### values

__type__

meme or memes

__description__

インデックスが uniqu の場合は meme を返します。
インデックスが multiple の場合は meme のリストを返します。

### add-object

インデックスにオブジェクトを追加する。

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |

### add-objects

インデックスにオブジェクトを追加する。

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |

### remove-object

インデックスからオブジェクトを削除する。

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |

### change-object

オブジェクトの値を変更した時に、<br>インデックスの値を変更する。

|        | name   | description |
|--------|--------|-------------|
| args   | index  |             |
|        | object |             |
| values | index  |             |
