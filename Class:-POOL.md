リレーショナルDBとかで言うところのDBインスタンスのクラスです。

このクラスにオブジェクトを入れて管理します。

## Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

## Slots

| slot                                              | description                                                                                            |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| [memes](#memes)                                   | オブジェクトをここで管理します。                                                                       |
| [indexes](#indexes)                               | インデックスをここで管理します。<br>しかしプライマリーキーである %id のインデックスは memes で管理します。 |
| [root-objects](#root-objects)                     | [廃棄予定] オブジェクトをここにためておきます。<br>廃棄後は memes がその代りとなります。                   |
| [index-objects](#index-objects)                   | [廃棄予定] インデックスをここで管理します。<br>廃棄後は indexes がその代りとなります。                     |
| [options](#options)                               |                                                                                                        |
| [directory](#directory)                           | 永続化したデータを保管するディレクトリです。                                                           |
| [snapshot](#snapshot)                             | 永続化する先(ファイル名)です。<br>保管単位毎にファイル名が存在します。<br>連想配列で保管しています。           |
| [transaction-log](#transaction-log)               |                                                                                                        |
| [transaction-log-stream](#transaction-log-stream) |                                                                                                        |
| [serializer](#serializer)                         | オブジェクトを永続化するための関数が入っています。                                                     |
| [deserializer](#deserializer)                     | 永続化したデータをオブジェクトに戻すための関数が入っています。                                         |
| [file-extension](#file-extension)                 |                                                                                                        |
| [serialization-state](#serialization-state)       |                                                                                                        |
| [transaction-hook](#transaction-hook)             |                                                                                                        |

__定義内容__

| slot                   | type                | :initform                  | :initarg          | :accessor/:reader              |
|------------------------|---------------------|----------------------------|-------------------|--------------------------------|
| memes                  | hash-table          | hash-table('eq)            | ---               | memes                          |
| indexes                | hash-table          | hash-table('eq)            | ---               | indexes                        |
| root-objects           | hash-table          | hash-table('eq)            | ---               | root-objects                   |
| index-objects          | hash-table          | hash-table('eq)            | ---               | index-objects                  |
| directory              | pathname            | ---                        | :directory        | get-directory                  |
| options                | hash-table          | hash-table('eq)            | ---               | ---                            |
| snapshot               | pathname            | ---                        | ---               | get-snapshot                   |
| transaction-log        | pathname            | ---                        | ---               | get-transaction-log            |
| transaction-log-stream | stream              | nil                        | ---               | get-transaction-log-stream     |
| serializer             | function            | #'serialize-xml            | :serializer       | get-serializer                 |
| deserializer           | function            | #'deserialize-xml          | :deserializer     | get-deserializer               |
| file-extension         | string              | "xml"                      | :file-extension   | get-file-extension             |
| serialization-state    | serialization-state | (make-serialization-state) | ---               | ---<br>get-serialization-state |
| transaction-hook       | function            | #'identity                 | :transaction-hook | get-transaction-hook           |

## Operator

### Managed Pool のメソッド

| target  | find                                                                                   | get                                                                                    | add                                                                                                          | remove                                                                                                                 | update                                                                                                       |
|---------|----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| indexes | ---                                                                                    | [get-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-get-index) | [tx-add-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-add-index)                 | [tx-remove-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-remove-index)                     | ---                                                                                                          |
| index   | ---                                                                                    | ---                                                                                    | [tx-add-meme-to-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-add-meme-to-index) | [tx-remove-meme-from-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-remove-meme-from-index) | ---                                                                                                          |
| memes   | ---                                                                                    | [get-memes](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-get-memes) | [tx-add-memes](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-add-memes)                 | [tx-remove-memes](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-remove-memes)                     | ---                                                                                                          |
| meme    | [find-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-find-meme) | [get-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-get-meme)   | [tx-create-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-create-meme)             | [tx-delete-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-delete-meme)                       | [tx-change-meme-slots](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-change-meme-slots) |
