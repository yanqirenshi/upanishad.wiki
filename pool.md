

# Description

# Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

# Slots

## 一覧

| slot                   | type                | :accessor                  |
|------------------------|---------------------|----------------------------|
| directory              | pathname            | get-directory              |
| root-objects           | hash-table          | get-root-objects           |
| options                | hash-table          | ---                        |
| snapshot               | pathname            | get-snapshot               |
| transaction-log        | pathname            | get-transaction-log        |
| transaction-log-stream | stream              | get-transaction-log-stream |
| serializer             | function            | get-serializer             |
| deserializer           | function            | get-deserializer           |
| file-extension         | string              | get-file-extension         |
| serialization-state    | serialization-state | ---                        |
| transaction-hook       | function            | get-transaction-hook       |
## directory

| parm      | value         |
|-----------|---------------|
| type      | pathname      |
| :initform | ---           |
| :reader   | ---           |
| :initarg  | :directory    |
| :accessor | get-directory |


## root-objects

| parm      | value                       |
|-----------|-----------------------------|
| type      | hash-table                  |
| :initform | (make-hash-table :test 'eq) |
| :reader   | ---                         |
| :initarg  | ---                         |
| :accessor | get-root-objects            |

## options

| parm      | value                       |
|-----------|-----------------------------|
| type      | hash-table                  |
| :initform | (make-hash-table :test 'eq) |
| :reader   | ---                         |
| :initarg  | ---                         |
| :accessor | ---                         |

## snapshot

| parm      | value        |
|-----------|--------------|
| type      | pathname     |
| :initform | ---          |
| :reader   | ---          |
| :initarg  | ---          |
| :accessor | get-snapshot |

## transaction-log

| parm      | value               |
|-----------|---------------------|
| type      | pathname            |
| :initform | ---                 |
| :reader   | ---                 |
| :initarg  | ---                 |
| :accessor | get-transaction-log |

## transaction-log-stream

| parm      | value                      |
|-----------|----------------------------|
| type      | stream                     |
| :initform | nil                        |
| :reader   | ---                        |
| :initarg  | ---                        |
| :accessor | get-transaction-log-stream |

## serializer

| parm      | value           |
|-----------|-----------------|
| type      | function        |
| :initform | #'serialize-xml |
| :reader   | ---             |
| :initarg  | :serializer     |
| :accessor | get-serializer  |

## deserializer

| parm      | value             |
|-----------|-------------------|
| type      | function          |
| :initform | #'deserialize-xml |
| :reader   | ---               |
| :initarg  | :deserializer     |
| :accessor | get-deserializer  |

## file-extension

| parm      | value              |
|-----------|--------------------|
| type      | string             |
| :initform | "xml"              |
| :reader   | ---                |
| :initarg  | :file-extension    |
| :accessor | get-file-extension |

## serialization-state

| parm      | value                      |
|-----------|----------------------------|
| type      | serialization-state        |
| :initform | (make-serialization-state) |
| :reader   | get-serialization-state    |
| :initarg  | ---                        |
| :accessor | ---                        |

## transaction-hook

| parm      | value                |
|-----------|----------------------|
| type      | function             |
| :initform | #'identity           |
| :reader   | ---                  |
| :initarg  | :transaction-hook    |
| :accessor | get-transaction-hook |
