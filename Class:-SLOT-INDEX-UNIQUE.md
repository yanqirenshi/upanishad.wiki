[[Package: UPANISHAD.INDEX]]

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

| type             | operator          | description                                                  |
|------------------|-------------------|--------------------------------------------------------------|
| Generic Function | __add-object__    | インデックスにオブジェクトを追加する。                       |
| Generic Function | __remove-object__ | インデックスからオブジェクトを削除する。                     |
| Function         | __change-object__ | オブジェクトの値を変更した時に、インデックスの値を変更する。 |

### add-object

__args__

__values__

index

__description__

1. "%id - meme" で既に存在する場合なにもしない。
2. meme が既に別の value で登録されている場合はエラーとする。
3. %id->value に登録する。
4. value->objects に登録する。
### remove-object

__args__

__values__

### change-object

__args__

__values__

## Description

???

## See Also

- [[Classes]]
- [[Class: SLOT INDEX]]
