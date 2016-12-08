Class: MEMES

# Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

## Slots

| slot           | accessor   | initarg     | initform          |
|----------------|------------|-------------|-------------------|
| __meme-class__ | meme-class | :meme-class | ---               |
| __meme-list__  | meme-list  | :meme-list  | nil               |
| __%id-index__  | %id-index  | :%id-index  | (make-hash-table) |

## Operators

| name            | args                      | values | type             |
|-----------------+---------------------------+--------+------------------|
| __get-meme__    | memes %id                 | ???    | function         |
| __add-meme__    | memes meme                | ???    | generic function |
| __make-memes__  | meme-class &key meme-list | ???    | generic function |
| __remove-meme__ | memes meme                | ???    | generic function |

## Description

???
