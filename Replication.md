master - slave で実現しているレプリケーションについて。

レプリケーションのメリットはここ参照。

[第4回　MongoDBのレプリケーションを構築してみよう @MongoDBでゆるふわDB体験](http://gihyo.jp/dev/serial/01/mongodb/0004)

# マスタ/スレーブ間の通信 
レプリケーションでのマスタ/スレーブ間は socket 通信しています。
socket 通信には [s-sysdeps](https://github.com/yanqirenshi/s-sysdeps) が利用されています。

その中でも利用しているオペレータは以下の三つだけになります。

| operator              | master-slave.lisp |
|-----------------------|-------------------|
| open-socket-stream    | ○                 |
| start-standard-server | ○                 |
| stop-server           | ○                 |
