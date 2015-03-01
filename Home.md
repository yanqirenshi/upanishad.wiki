``` text
Contents
1. どこから来た？
2. どこへ行く？
3. どんな機能がある？
4. 基本的な仕組み 
5. 他のどうでもエエこと。
```

# どこから来た？
[cl-prevalence](https://common-lisp.net/project/cl-prevalence/) からフォークしたプロジェクトです。

# どこへ行く？
MongoDB をひとつの目標にしています。

主に解決したいのは以下の問題です。

1. Windows とかで MySQL とか Oracle に繋ぐのが困難。(理由は様々)
2. CLOSオブジェクトをそのまま保管したい。
3. 簡単ですぐ使えるものが欲しい。

# どんな機能がある？

| 機能            | 説明          |
|-----------------|---------------|
| [[Transaction]] | 実装済み       |
| [[Index]]       | 実装済み       |
| [[Replication]] | 実装済み       |
| [[Sharding]]	  | 未実装         |
| [[Backup]]	  | 未実装         |


# 基本的な仕組み
## クラス構造(基本) 
この三つの基本構造を理解すれば利用することが可能です。

| class       | description                               | parent                                                             | file                                                                                                        |
|-------------|-------------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| [[meme]]       | 管理していオブジェクトのスーパークラス    | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp) |
| [[pool]]        | [[atman]] を管理するクラス。                  | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                 |
| [[transaction]] | トランザクション処理を生成/実行するクラス | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                 |


[RDB](http://ja.wikipedia.org/wiki/%E9%96%A2%E4%BF%82%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9) に置き換えて考えると以下のようになるんよ。
あくあでイメージじゃけぇね。

| description                               | class                         |
|-------------------------------------------|-------------------------------|
| テーブルのレコード                        | [[atman]]                         |
| テーブル                                  | [[pool]] の root-objects スロット |
| データベース                              | [[pool]]                          |
| Oracle で言うところの REDO ログを出力する | [[transaction]]                   |

## 全体構成のイメージ図 

```txt
 +-------------------------------+
 | pool                          |
 |                               |
 | [object id counter]           |
 |                               |
 | +--------------------------+  |
 | | root-object (hash-table) |  |
 | |-------+------------------|  |
 | | Key   | object class     |  |
 | | value | list             |  |
 | +--------------------------+  |
 +-------------------------------+
```

# 他のどうでもエエこと。

## プロジェクト名の由来
プロジェクト名は [ウパニシャッド](https://ja.wikipedia.org/wiki/%E3%82%A6%E3%83%91%E3%83%8B%E3%82%B7%E3%83%A3%E3%83%83%E3%83%89)哲学のアートマン思想([梵我一如](http://ja.wikipedia.org/wiki/%E3%82%A6%E3%83%91%E3%83%8B%E3%82%B7%E3%83%A3%E3%83%83%E3%83%89))に良く似ているところから来ています。
まぁ、ヨギーなんで影響を受けているんです。

## 利用実績
[Graph database](https://en.wikipedia.org/wiki/Graph_database)の [森羅万象](https://github.com/yanqirenshi/shinrabanshou) では永続化層にこの Upanishad を利用しています。
