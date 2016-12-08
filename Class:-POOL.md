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
### Execute

| operator                              | description |
|---------------------------------------|-------------|
| [[Generic Function: LOG TRANSACTION]] |             |
| [[Generic Function: EXECUTE ON]]      |             |
| [[Generic Function: EXECUTE]]         |             |

### Closing

| operator                                 | description |
|------------------------------------------|-------------|
| [[Generic Function: CLOSE OPEN STREAMS]] |             |
| [[Generic Function: STOP]]               |             |
| [[Generic Function: DELETE ALL FILES]]   |             |
| [[Generic Function: CLEAR-OBJECTS]]      |             |
| [[Generic Function: TOTALLY-DESTROY]]    |             |

### Make

| operator                       | description |
|--------------------------------|-------------|
| [[Function: MAKE-POOL]]        |             |
| [[Function: MAKE-TRANSACTION]] |             |

### Managed Pool のメソッド

| target  | get/find                                                          | add/remove                                                                                      | update                                     |
|---------|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------|
| indexes | [[get index|Generic Function: get index]]<br>---                            | [[tx add index|Generic Function: tx add index]]         <br> [[tx remove index|Generic Function: tx remove index]]           | ---                                        |
| index   | ---<br>---                                                        | [[tx add meme to index|Generic Function: tx add meme to index]] <br> [[tx remove meme from index|Generic Function: tx remove meme from index]] | ---                                        |
| memes   | [[get memes|Generic Function: get memes]]<br>---                            | [[tx add memes|Generic Function: tx add memes]]         <br> [[tx remove memes|Generic Function: tx remove memes]]           | ---                                        |
| meme    | [[get meme|Generic Function: get meme]]<br>[[find meme|Generic Function: find meme]] | [[tx create meme|Generic Function: tx create meme]]       <br> [[tx delete meme|Generic Function: tx delete meme]]            | [[tx change meme slots|Generic Function: tx change meme slots]] |
