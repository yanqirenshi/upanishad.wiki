

# Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

# Slots

## type

| slot                   | type                | :initform                   |
|------------------------|---------------------|-----------------------------|
| directory              | pathname            | ---                         |
| root-objects           | hash-table          | (make-hash-table :test 'eq) |
| options                | hash-table          | (make-hash-table :test 'eq) |
| snapshot               | pathname            | ---                         |
| transaction-log        | pathname            | ---                         |
| transaction-log-stream | stream              | nil                         |
| serializer             | function            | #'serialize-xml             |
| deserializer           | function            | #'deserialize-xml           |
| file-extension         | string              | "xml"                       |
| serialization-state    | serialization-state | (make-serialization-state)  |
| transaction-hook       | function            | #'identity                  |

## define

| slot                   | :reader                 | :initarg          | :accessor                  |
|------------------------|-------------------------|-------------------|----------------------------|
| directory              | ---                     | :directory        | get-directory              |
| root-objects           | ---                     | ---               | get-root-objects           |
| options                | ---                     | ---               | ---                        |
| snapshot               | ---                     | ---               | get-snapshot               |
| transaction-log        | ---                     | ---               | get-transaction-log        |
| transaction-log-stream | ---                     | ---               | get-transaction-log-stream |
| serializer             | ---                     | :serializer       | get-serializer             |
| deserializer           | ---                     | :deserializer     | get-deserializer           |
| file-extension         | ---                     | :file-extension   | get-file-extension         |
| serialization-state    | get-serialization-state | ---               | ---                        |
| transaction-hook       | ---                     | :transaction-hook | get-transaction-hook       |



# Description



