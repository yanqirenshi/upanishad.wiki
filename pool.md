
# Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

# Slots
| slot                   | type                | :reader                 | :initarg          | :accessor                  | :initform                   |
|------------------------|---------------------|-------------------------|-------------------|----------------------------|-----------------------------|
| directory              | pathname            | ---                     | :directory        | get-directory              | ---                         |
| root-objects           | hash-table          | ---                     | ---               | get-root-objects           | (make-hash-table :test 'eq) |
| options                | hash-table          | ---                     | ---               | ---                        | (make-hash-table :test 'eq) |
| snapshot               | pathname            | ---                     | ---               | get-snapshot               | ---                         |
| transaction-log        | pathname            | ---                     | ---               | get-transaction-log        | ---                         |
| transaction-log-stream | stream              | ---                     | ---               | get-transaction-log-stream | nil                         |
| serializer             | function            | ---                     | :serializer       | get-serializer             | #'serialize-xml             |
| deserializer           | function            | ---                     | :deserializer     | get-deserializer           | #'deserialize-xml           |
| file-extension         | string              | ---                     | :file-extension   | get-file-extension         | "xml"                       |
| serialization-state    | serialization-state | get-serialization-state | ---               | ---                        | (make-serialization-state)  |
| transaction-hook       | function            | ---                     | :transaction-hook | get-transaction-hook       | #'identity                  |

# Description