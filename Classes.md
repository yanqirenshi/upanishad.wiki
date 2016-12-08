クラス構成について説明します。

> Contents  
1. Graph  
2. List


# Graph
``` text
                               +---+
                               | t |
                               +---+
                                 |
      +--------------------------o--------------------------------------o------------------+                                        
      |                                                                 |                  |                                        
 +---------+                                                            |                  |                                        
 | brahman |                                                            |                  |                                        
 |=========|                                                            |                  |                                        
 |---------|                                                            |                  |                                        
 +---------+                                                            |                  |                                        
      ^                                                                 |                  |                                        
      |                                                                 |                  |                                        
      +--------------------------o-----------------------+              |                  |                                        
      |                          |                       |              |                  |                                        
 +---------+                     |                       |              |                  |                                        
 | atman   |                     |                       |              |                  |                                        
 |=========|                     |                       |              |                  |                                        
 |r id     |                     |                       |              |                  |                                        
 |---------|                     |                       |              |                  |                                        
 +---------+                     |                       |              |                  |                                        
      ^                          |                       |              |                  |                                        
      |                          |                       |              |                  |                                        
 +------------+     +-------------------------+    +-------------+      |              +-------+                                    
 | meme       |     | pool                    |    | transaction |      |              | index |                                    
 |============|     |=========================|    |=============|      |              |=======|                                    
 |------------|     |a directory              |    |a args       |      |              |-------|                                    
 +------------+     |a root-objects           |    |a function   |      |              +-------+                                    
      ^             |- options                |    |-------------|      |                  |                                        
      |             |a snapshot               |    +-------------+      |            +----------------+                             
 +------------+     |a transaction-log        |                         |            | slot-index     |                             
 | blob       |     |a transaction-log-stream |                         |            |================|                             
 |============|     |a serializer             |                         |            |a class-symbol  |                             
 |a name      |     |a deserializer           |                         |            |a slot-symbol   |                             
 |r size      |     |a file-extension         |                         |            |a object->value |                             
 |a mime-type |     |r serialization-state    |                         |            |----------------|                             
 |a keywords  |     |a transaction-hook       |                 +--------------+     +----------------+                             
 |------------|     |a memes                  |<----------------| memes        |           |                                        
 +------------+     |a indexes                |                 |==============|           +----------------------------+           
                    |-------------------------|                 | a meme-class |           |                            |           
                    +-------------------------+                 | a meme-list  |     +-------------------+     +-------------------+
                                 ^                              | a %id-index  |<----| slot-index-unique |     | slot-index-unique |
                                 |                              |--------------|     |===================|     |===================|
                          +--------------+                      +--------------+     |a contents         |     |a contents         |
                          | guarded-pool |                                           |a value->object    |     |a value->objects   |
                          |==============|                                           |-------------------|     |-------------------|
                          |a guard       |                                           +-------------------+     +-------------------+
                          |--------------|
                          +--------------+
```

# List
| class                          | parent                                                             | file                                                                                                                          |
|--------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| [[Class: BRAHMAN]]             | [[Class: BRAHMAN]]                                                 | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp)                   |
| [[Class: ATMAN]]               | [[Class: BRAHMAN]]                                                 | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp)                   |
| [[Class: MEME]]                | [[Class: ATMAN]]                                                   | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp)                   |
| [[Class: BLOB]]                | [[Class: MEME]]                                                    | [blob.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/blob.lisp)                                               |
| [[Class: POOL]]                | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                                   |
| [[Class: GUARDED-POOL]]        | [[Class: POOL]]                                                    | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                                   |
| [[Class: TRANSACTION]]         | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                                   |
| [[Class: SERIALIZATION-STATE]] | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [serialization/serialization.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/serialization/serialization.lisp) |
| [[Class: MEMES]]               | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) |                                                                                                                               |
| [[Class: INDEX]]               | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) |                                                                                                                               |
| [[Class: SLOT-INDEX]]          | [[Class: INDEX]]                                                   |                                                                                                                               |
| [[Class: SLOT-INDEX-UNIQUE]]   | [[Class: SLOT-INDEX]]                                              |                                                                                                                               |
| [[Class: SLOT-INDEX-UNIQUE]]   | [[Class: SLOT-INDEX]]                                              |                                                                                                                               |
