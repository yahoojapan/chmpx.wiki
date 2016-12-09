# Usage [![To Japanese](../wiki/images/en.png)](Usage_jpn)
After building CHMPX, you can check the operation by the following procedure.

## Sample Configuration
The following is the configuration used for CHMPX test. please refer.

### For server node.
- Configuration file formatted by INI
[test_server.ini](https://github.com/yahoojapan/chmpx/blob/master/tests/test_server.ini)
- Configuration file formatted by YAML
[test_server.yaml](https://github.com/yahoojapan/chmpx/blob/master/tests/test_server.yaml)
- Configuration file formatted by JSON
[test_server.json](https://github.com/yahoojapan/chmpx/blob/master/tests/test_server.json)
- Configuration by string of JSON
The character string after "SERVER=" in the [test_json_string.data](https://github.com/yahoojapan/chmpx/blob/master/tests/test_json_string.data) file

### For slave node
- Configuration file formatted by INI
[test_slave.ini](https://github.com/yahoojapan/chmpx/blob/master/tests/test_slave.ini)
- Configuration file formatted by YAML
[test_slave.yaml](https://github.com/yahoojapan/chmpx/blob/master/tests/test_slave.yaml)
- Configuration file formatted by JSON
[test_slave.json](https://github.com/yahoojapan/chmpx/blob/master/tests/test_slave.json)
- Configuration by string of JSON
The character string after "SLAVE=" in the [test_json_string.data](https://github.com/yahoojapan/chmpx/blob/master/tests/test_json_string.data) file

## Operation check
1. Building and installing

1. Run CHMPX for server node
 ```
$ chmpx -conf test_server.ini
 ```

1. Run server program(chmpxbench server mode) which joins server node CHMPX
 ```
$ chmpxbench -s -conf test_server.ini -l 0 -proccnt 1 -threadcnt 1 -ta -dl 128 -pr -g err -dummykey TEST
 ```

1. Run CHMPX for slave node
 ```
$ chmpx -conf test_slave.ini
 ```

1. Run client program(chmpxbench client mode) which joins slave node CHMPX
 ```
$ chmpxbench -c -conf test_slave.ini -l 1 -proccnt 1 -threadcnt 1 -ta -dl 128 -pr -g err -dummykey TEST
 ```
_If there is no error with the above operation, there is no problem._

1. Exit all programs  
Send signal HUP to all programs (chmpx, chmpxbench), and it will exit automatically.
