# Interactive python

Python を対話的に (Interactive) に動かす。

## 解説

ssh で ev3dev にログイン後 `python3` コマンドを単独で起動する。
```
$ python3
```

すると、次のような画面が表示される
```
Python 3.5.3 (default, Sep 27 2018, 17:25:39) 
[GCC 6.3.0 20170516] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```
`>>>` の表示は python が入力を受け付けている状態を示す。

対話モードで Hello world を表示するプログラムは次のようになる。
```
>>> print("hello world")
hello world
```
ファイルに記述した場合と違い `#!/usr/bin/python3` の記述は不要である。
また入力された文は即時に読み込まれ、結果も文の直後に画面に表示される。

対話モードを終了するには `exit()` 関数、または、Ctrl-D を押す。
```
>>> exit()
robot@ev3dev:~$ 
```

対話モードで if 文や while 文、または関数定義のような複文も書くことができる。
以下の例は、2つの入力を受け取り、大きい方の数値を表示する関数とその実行例である。
```
>>> def comp(a, b):
... 	if (a > b):
... 	      print(a)
...	else:
...	      print(b)x
...
>>> comp(3*9, 4*5)
27
>>>
```
ファイルにプログラムを書くときと同様に、インデントを揃える必要があるので注意する。
また、複文の最後は空行で締める必要がある (上記の例では、`comp(3*9, 4*5)` の前に空行がある)。
