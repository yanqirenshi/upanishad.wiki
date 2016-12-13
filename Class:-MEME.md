[[Class: MEME]] を管理するためのクラスです。

RDBで言うところのテーブルのようなものです。

プライマリ・キーは [[Class: MEME]] の %id です。
そのプライマリ・キーを管理しているのはこのクラスです。

%id-index スロットがプライマリ・キーを保持しています。

# Class Precedence List
[t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm)

## Slots

| slot                          | accessor   | initarg     | initform          |
|-------------------------------|------------|-------------|-------------------|
| __[meme-class](#meme-class)__ | meme-class | :meme-class | ---               |
| __[meme-list](#meme-list)__   | meme-list  | :meme-list  | nil               |
| __[%id-index](#%id-index)__   | %id-index  | :%id-index  | (make-hash-table) |

### meme-class
このクラスで管理する meme クラスです。

### meme-list
meme のリストです。

### %id-index
meme のプライマリ・インデックスです。

| element | description |
|---------|-------------|
| key     | meme の %id |
| value   | meme        |

## Operators

| name            | args                      | values | type             |
|-----------------|---------------------------|--------|------------------|
| __get-meme__    | memes %id                 | ???    | function         |
| __add-meme__    | memes meme                | ???    | generic function |
| __make-memes__  | meme-class &key meme-list | ???    | generic function |
| __remove-meme__ | memes meme                | ???    | generic function |

## Description

meme はリストと連想配列(プライマリ・インデックス)の二種類で管理しています。

もとはプライマリ・インデックスのみで管理しようとしてました。
ですが、meme の一覧を取得する処理で毎回連想配列からmemeを抽出するのも「アレかなぁ」と思いリストを追加しています。

まぁ削除するときはリストを全部走査しないとイケないので、まぁそれはそれでアレですが。
オブジェクトのアドレスで比較できるからまぁいいかな。と。

もし処理速度に問題あれば、それはその時考えようと。
