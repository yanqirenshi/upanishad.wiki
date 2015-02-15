upanishad を利用する上ので基本的な内容を説明します。


# 基本のクラス構造
upanishad の仕組みを理解するには以下の三つのクラスを理解してください。

| class       | description                               | parent                                                             | file                                                                                                        |
|-------------|-------------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| [[atman]]       | 管理していオブジェクトのスーパークラス    | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [managed-prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/managed-prevalence.lisp) |
| [[pool]]        | [[atman]] を管理するクラス。                  | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                 |
| [[transaction]] | トランザクション処理を生成/実行するクラス | [t](http://www.lispworks.com/documentation/lw61/CLHS/Body/t_t.htm) | [prevalence.lisp](https://github.com/yanqirenshi/upanishad/blob/master/src/prevalence.lisp)                 |



[RDB](http://ja.wikipedia.org/wiki/%E9%96%A2%E4%BF%82%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9) に置き換えて考えると以下のようになります。

| description                               | class                         |
|-------------------------------------------|-------------------------------|
| テーブルのレコード                        | [[atman]]                         |
| テーブル                                  | [[pool]] の root-objects スロット |
| データベース                              | [[pool]]                          |
| Oracle で言うところの REDO ログを出力する | [[transaction]]                   |



# 基本的な仕組み

