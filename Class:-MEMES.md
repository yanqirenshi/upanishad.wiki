# Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

## Slots

| slot       | accessor   | initarg     | initform          |
|------------|------------|-------------|-------------------|
| meme-class | meme-class | :meme-class | ---               |
| meme-list  | meme-list  | :meme-list  | nil               |
| %id-index  | %id-index  | :%id-index  | (make-hash-table) |

## Operators


(defun get-meme (memes %id)
(defgeneric add-meme (memes meme)
(defgeneric make-memes (meme-class &key meme-list)
(defgeneric remove-meme (memes meme)

## Description
