[[Package: UPANISHAD.INDEX]]

# Class Precedence List

[[Class: INDEX]]

## Slots

| slot                              | type | accessor     | reader | initarg       |
|-----------------------------------|------|--------------|--------|---------------|
| __[class-symbol](#class-symbol)__ |      | class-symbol | ---    | :class-symbol |
| __[slot-symbol](#slot-symbol)__   |      | slot-symbol  | ---    | :slot-symbol  |
| __[%id->value](#%id->value)__     |      | %id->value   | ---    | :%id->value   |

### class-symbol

#### 初期値

`nil`

### slot-symbol
対象のクラスのインデックス

#### 初期値

`nil`

### %id->value

%id と value の関係を保持している連想配列。

meme から登録されている値を取得する。

このスロットにより meme が index に登録されているか確認が可能。

連想配列のキーと値は以下の通り。

|       | type     | description                              |
|-------|----------|------------------------------------------|
| key   | integer  | meme の %id                              |
| value | いろいろ | インデックスに登録されているスロットの値 |

#### 初期値
`(make-hash-table :test '=)`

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
- [[Class: INDEX]]
- [[Class: SLOT INDEX UNIQUE]]
- [[Class: SLOT INDEX MULTIPLE]]
