# 使い方 [![To English](../wiki/images/jp.png)](Usage)
## サンプルコンフィグレーション
CHMPXの利用するコンフィグレーションのサンプルを示します。

### サーバーノード
- INI形式
[test_server.ini](https://github.com/yahoojapan/chmpx/blob/master/tests/test_server.ini)
- YAML形式
[test_server.yaml](https://github.com/yahoojapan/chmpx/blob/master/tests/test_server.yaml)
- JSON形式
[test_server.json](https://github.com/yahoojapan/chmpx/blob/master/tests/test_server.json)
- JSON文字列
[test_json_string.data](https://github.com/yahoojapan/chmpx/blob/master/tests/test_json_string.data) ファイルの中の "SERVER=" の以降の文字列

### スレーブノード
- INI形式
[test_slave.ini](https://github.com/yahoojapan/chmpx/blob/master/tests/test_slave.ini)
- YAML形式
[test_slave.yaml](https://github.com/yahoojapan/chmpx/blob/master/tests/test_slave.yaml)
- JSON形式
[test_slave.json](https://github.com/yahoojapan/chmpx/blob/master/tests/test_slave.json)
- JSON文字列
[test_json_string.data](https://github.com/yahoojapan/chmpx/blob/master/tests/test_json_string.data) ファイルの中の "SLAVE=" の以降の文字列

## 簡単な動作確認
CHMPXをビルドした後で、動作確認をしてみます。

1. ビルド成功

1. CHMPXサーバーノードを起動
 ```
$ chmpx -conf test_server.ini
 ```

1. サーバープログラムを起動
 ```
$ chmpxbench -s -conf test_server.ini -l 0 -proccnt 1 -threadcnt 1 -ta -dl 128 -pr -g err -dummykey TEST
 ```

1. CHMPXスレーブノード起動
 ```
$ chmpx -conf test_slave.ini
 ```

1. クライアントプログラムを起動
 ```
$ chmpxbench -c -conf test_slave.ini -l 1 -proccnt 1 -threadcnt 1 -ta -dl 128 -pr -g err -dummykey TEST
 ```

以上の動作でエラーが出なければ問題ありません。

## プログラムの終了
chmpx、chmpxbenchともにシグナルHUPを送ります。  
自動的に終了します。
