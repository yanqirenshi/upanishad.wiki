リレーショナルDBとかで言うところのDBインスタンスのクラスです。

このクラスにオブジェクトを入れて管理します。

## Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

## Slots

| slot                             | description                                                                                                |
|----------------------------------|------------------------------------------------------------------------------------------------------------|
| [[memes|Slot: MEMES]]                  | オブジェクトをここで管理します。                                                                           |
| [[indexes|Slot: INDEXES]]                | インデックスをここで管理します。<br>しかしプライマリーキーである %id のインデックスは memes で管理します。 |
| [[root-objects|Slot: ROOT-OBJECTS]]           | [廃棄予定] オブジェクトをここにためておきます。<br>廃棄後は memes がその代りとなります。                   |
| [[index-objects|Slot: INDEX-OBJECTS]]          | [廃棄予定] インデックスをここで管理します。<br>廃棄後は indexes がその代りとなります。                     |
| [[options|Slot: OPTIONS]]                |                                                                                                            |
| [[directory|Slot: DIRECTORY]]              | 永続化したデータを保管するディレクトリです。                                                               |
| [[snapshot|Slot: SNAPSHOT]]               | 永続化する先(ファイル名)です。<br>保管単位毎にファイル名が存在します。<br>連想配列で保管しています。       |
| [[transaction-log|Slot: TRANSACTION-LOG]]        |                                                                                                            |
| [[transaction-log-stream|Slot: TRANSACTION-LOG-STREAM]] |                                                                                                            |
| [[serializer|Slot: SERIALIZER]]             | オブジェクトを永続化するための関数が入っています。                                                         |
| [[deserializer|Slot: DESERIALIZER]]           | 永続化したデータをオブジェクトに戻すための関数が入っています。                                             |
| [[file-extension|Slot: FILE-EXTENSION]]         |                                                                                                            |
| [[serialization-state|Slot: SERIALIZATION-STATE]]    |                                                                                                            |
| [[transaction-hook|Slot: TRANSACTION-HOOK]]       |                                                                                                            |


## Operator

### Managed Pool のメソッド

| target  | find                                                                                   | get                                                                                    | add                                                                                                          | remove                                                                                                                 | update                                                                                                       |
|---------|----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| indexes | ---                                                                                    | [get-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-get-index) | [tx-add-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-add-index)                 | [tx-remove-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-remove-index)                     | ---                                                                                                          |
| index   | ---                                                                                    | ---                                                                                    | [tx-add-meme-to-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-add-meme-to-index) | [tx-remove-meme-from-index](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-remove-meme-from-index) | ---                                                                                                          |
| memes   | ---                                                                                    | [get-memes](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-get-memes) | [tx-add-memes](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-add-memes)                 | [tx-remove-memes](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-remove-memes)                     | ---                                                                                                          |
| meme    | [find-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-find-meme) | [get-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-get-meme)   | [tx-create-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-create-meme)             | [tx-delete-meme](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-delete-meme)                       | [tx-change-meme-slots](https://github.com/yanqirenshi/upanishad/wiki/Generic-Function:-tx-change-meme-slots) |
