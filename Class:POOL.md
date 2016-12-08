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

### memes
### indexes
### root-objects

| parm      | value                       |
|-----------|-----------------------------|
| type      | hash-table                  |
| :initform | (make-hash-table :test 'eq) |
| :reader   | ---                         |
| :initarg  | ---                         |
| :accessor | get-root-objects            |

### index-objects
### directory

| parm      | value         |
|-----------|---------------|
| type      | pathname      |
| :initform | ---           |
| :reader   | ---           |
| :initarg  | :directory    |
| :accessor | get-directory |


### options

| parm      | value                       |
|-----------|-----------------------------|
| type      | hash-table                  |
| :initform | (make-hash-table :test 'eq) |
| :reader   | ---                         |
| :initarg  | ---                         |
| :accessor | ---                         |

### snapshot

| parm      | value        |
|-----------|--------------|
| type      | pathname     |
| :initform | ---          |
| :reader   | ---          |
| :initarg  | ---          |
| :accessor | get-snapshot |

### transaction-log

| parm      | value               |
|-----------|---------------------|
| type      | pathname            |
| :initform | ---                 |
| :reader   | ---                 |
| :initarg  | ---                 |
| :accessor | get-transaction-log |

### transaction-log-stream

| parm      | value                      |
|-----------|----------------------------|
| type      | stream                     |
| :initform | nil                        |
| :reader   | ---                        |
| :initarg  | ---                        |
| :accessor | get-transaction-log-stream |

### serializer

| parm      | value           |
|-----------|-----------------|
| type      | function        |
| :initform | #'serialize-xml |
| :reader   | ---             |
| :initarg  | :serializer     |
| :accessor | get-serializer  |

### deserializer

| parm      | value             |
|-----------|-------------------|
| type      | function          |
| :initform | #'deserialize-xml |
| :reader   | ---               |
| :initarg  | :deserializer     |
| :accessor | get-deserializer  |

### file-extension

| parm      | value              |
|-----------|--------------------|
| type      | string             |
| :initform | "xml"              |
| :reader   | ---                |
| :initarg  | :file-extension    |
| :accessor | get-file-extension |

### serialization-state

| parm      | value                      |
|-----------|----------------------------|
| type      | serialization-state        |
| :initform | (make-serialization-state) |
| :reader   | get-serialization-state    |
| :initarg  | ---                        |
| :accessor | ---                        |

### transaction-hook

| parm      | value                |
|-----------|----------------------|
| type      | function             |
| :initform | #'identity           |
| :reader   | ---                  |
| :initarg  | :transaction-hook    |
| :accessor | get-transaction-hook |

## Operator

### Managed Pool のメソッド

| target  | find      | get       | add                  | remove                    | update               |
|---------|-----------|-----------|----------------------|---------------------------|----------------------|
| indexes | ---       | get-index | tx-add-index         | tx-remove-index           | ---                  |
| index   | ---       | ---       | tx-add-meme-to-index | tx-remove-meme-from-index | ---                  |
| memes   | ---       | get-memes | tx-add-memes         | tx-remove-memes           | ---                  |
| meme    | find-meme | get-meme  | tx-create-meme       | tx-delete-meme            | tx-change-meme-slots |
