クラス構成について説明します。

> Contents  
1. Graph  
2. List


# Graph
``` text
 +---------+
 | brahman |
 |=========|
 |---------|
 +---------+
      ^
      |
      +--------------------------+-----------------------+
      |                          |                       |
 +---------+                     |                       |
 | atman   |                     |                       |
 |=========|                     |                       |
 |r id     |                     |                       |
 |---------|                     |                       |
 +---------+                     |                       |
      ^                          |                       |
      |                          |                       |
 +------------+     +-------------------------+    +-------------+
 | meme       |     | pool                    |    | transaction |
 |============|     |=========================|    |=============|
 |------------|     |a directory              |    |a args       |
 +------------+     |a root-objects           |    |a function   |
      ^             |- options                |    |-------------|
      |             |a snapshot               |    +-------------+
 +------------+     |a transaction-log        |
 | blob       |     |a transaction-log-stream |
 |============|     |a serializer             |
 |a name      |     |a deserializer           |
 |r size      |     |a file-extension         |
 |a mime-type |     |r serialization-state    |
 |a keywords  |     |a transaction-hook       |
 |------------|     |-------------------------|
 +------------+     +-------------------------+
                                 ^
                                 |
                          +--------------+
                          | guarded-pool |
                          |==============|
                          |a guard       |
                          |--------------|
                          +--------------+
```

# List
| class                     | parent                                                             | file                                                                                                                          |
|---------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| [[Class:BRAHMAN]]             | [[Class:BRAHMAN]]                                                      | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp)                   |
| [[Class:ATMAN]]               | [[Class:BRAHMAN]]                                                      | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp)                   |
| [[Class:MEME]]                | [[Class:ATMAN]]                                                        | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp)                   |
| [[Class:BLOB]]                | [[Class:MEME]]                                                         | [blob.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/blob.lisp)                                               |
| [[Class:POOL]]                | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                                   |
| [[Class:GUARDED-POOL]]        | [[Class:POOL]]                                                         | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                                   |
| [[Class:TRANSACTION]]         | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                                   |
| [[Class:SERIALIZATION-STATE]] | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [serialization/serialization.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/serialization/serialization.lisp) |
|                           |                                                                    |                                                                                                                               |

