# Hello world

ev3dev で Hello world を動かす

## 大まかな流れ

1. ssh でログイン
2. プログラムを書く
3. 実行

## 詳細

1. ssh でログイン

   Bluetooth もしくは USB を使って PC と ev3dev をネットワーク接続する
   
   1. Bluetooth でネットワーク接続

      (ev3 本体画面の操作)

      /[Wireless and Networks]/[Tethering]/[Bluetooth] を選択する。
      画面左上に IP アドレスが表示されているのを確認する (例. 192.168.0.1)。
      場合によっては表示が消えている場合がある。
      その場合は /[Wireless and Networks]/[Tethering]/[Network Info] から確認する。

      /[Wireless and Networks]/[Bluetooth]/[Powered] を選択する。\
      (**注意**) モータを接続したまま起動すると [Bluetooth] の項目が Not available となるバグがある。その場合は再起動して天に祈る。それでも Not available となる場合があるが、やっぱり再起動する。

      /[Wireless and Networks]/[Bluetooth]/[Start Scan] を選択する。

      /[Wireless and Networks]/[Bluetooth]/[Devices]-[接続先PC]/[Pair] を選択する。

      PIN (513338のような数列) が表示されるので [Accept] を選択。同じく PC 側でも接続を受け入れる。
      これで ev3dev 側、PC 側双方でお互いのことが Bluetooth 機器として見えるようになったが、
      この時点ではまだネットワーク接続は完了していない。

      (PC の操作)

      PC 側で Bluetooth のデバイス一覧画面から ev3dev を選択しネットワーク接続する (Windows の場合、
      「パーソナルエリアネットワーク接続」、Mac OS の場合「ネットワーク接続」のような項目があるはず)

      ev3dev 側で「Authorize service BNEP?」と聞かれる場合は [Accept] を選択する。

      以上で Bluetooth による接続は完了。

   2. USB でネットワーク接続

      (ev3本体画面の操作)

       /[Wireless and Networks]/[Tethering]/[Gadget] を選択する。\
       (**注意**) 一度 ON にしてから OFF すると、再度 ON には出来なくなるバグがある。
       この場合は ev3dev の再起動が必要。

       PC と USB で接続する。

       以上で USB による接続は完了。

   3. PC から ev3dev に ssh 接続

      ssh クライアント (例. teraterm) を開き、接続先を以下の通りに指定する。

      - 接続先ホスト: ev3dev.local (ev3devのIPアドレスでも可)
      - 接続先ユーザ名: robot
      - パスワード: maker

      初めての接続時には、
      ```
      The authenticity of host 'ev3dev.local (fe80::5c46:5dff:feb8:92c6%en2)' can't be established.
      ECDSA key fingerprint is SHA256:sNNNlUWTtDtWX0CbCLcC83h8Yohuql2x2f6elfXKf+c.
      Are you sure you want to continue connecting (yes/no)?
      ```

      みたいなことを聞かれるので [yes] と答える (ちなみに上記の文を説明すると、
      このマシンには初めて接続するけど、接続して大丈夫?と聞いている)。
      2回目以降の接続時は聞かれない。

      接続に成功すると、
      ```
      Linux ev3dev 4.14.96-ev3dev-2.3.2-ev3 #1 PREEMPT Sun Jan 27 21:27:35 CST 2019 armv5tejl
                   _____     _
         _____   _|___ /  __| | _____   __
        / _ \ \ / / |_ \ / _` |/ _ \ \ / /
       |  __/\ V / ___) | (_| |  __/\ V /
        \___| \_/ |____/ \__,_|\___| \_/

      Debian stretch on LEGO MINDSTORMS EV3!
      Last login: Mon Mar  4 08:30:51 2019 from fe80::f5da:1009:1b49:354d%tether
      robot@ev3dev:~$
      ```
      上記と同様の画面がターミナルには表示される。この後の操作はシェルの操作となるので、
      忘れた人はプログラミング演習1の学習内容を思い出すか、教材を引っ張ってきてください。

2. プログラムを書く

   接続できたらエディタ (`nano`) を開いて Hello world プログラムを書く。
   ```
   nano helloworld
   ```

   終了と保存は次のキーを使う(`^`は Ctrlキーを表す)。

   - ^X (Exit, エディタを終了)
   - ^O (Write Out, 名前を付けて保存)

   他の操作 (カーソルの移動とか、文字消去) は直感的にわかると思うので自分でなんとかしてください
   (一応 `nano` の画面下部にもコマンド一覧が載ってます)。

   Hello world プログラムの中身は次の通り。
   ```python
   #!/usr/bin/python3
   print("hello world")
   ```

   1行目は、「これは python のプログラムです」と OS に伝えるためのおまじない。

   2行目は `print()` 関数を使って `hello world` を出力させる命令。

3. 実行

   大まかに2つの方法がある。ssh で接続してターミナル越しに実行する方法と、
   ev3 本体画面からプログラムを選択して実行する方法の2つ。

   1. ssh 越しの実行

      プログラムを実行するとターミナル上に `hello world` と出力される (ev3 本体の画面ではない)。

      実行例
      ```
      $ ls
      helloworld
      $ python3 helloworld
      hello world
      ```

      `python3` と打たずに実行する方法もある。その場合は `chmod` コマンドで実行権限を付与する
      (実行権限って何?って気になった人は [補足資料](#補足) を参考にすること)。

      実行例
      ```
      $ ls
      helloworld
      $ chmod 744 helloworld # 実行権限の付与
      $ ./helloworld
      Hello world
      ```

   2. ev3 本体画面からの実行

      事前に ssh 接続から実行したいファイルに実行権限の付与 (上記の `chmod 744`) を済ませる必要がある。

      /[File Browser]/[実行ファイル (`helloworld`)] を選択するとプログラムが実行される。
      今回の Hello world プログラムの場合は一瞬画面左上に `Hello world` と表示される
      (すぐ消えるし、見辛いのでよく分からないと思う)。


以上で Hello world は終わり。別ページで
[センサ](#Sensor) の話と [モータ](#Motor) の話があります。次はそこへ行きましょう。


## 補足

以下ファイルの権限や `chmod` について忘れている人向けの説明。
ファイルの権限っていうのが気になる人だけ読めばいいと思います
(この先プログラム作成、実行するのに必要な知識ではないので)。
```
$ # 左の -rw-r--r-- に注目
$ ls -l
total 4
-rw-r--r--  1 robot  robot  ??  10  3  21:21
```

`-rw-r--r--`がファイルに与えられた権限で左から、

- `-`: 普通のファイル。ディレクトリの場合は`d`
- `rw-`: 所有ユーザ (ここでは robot) が読み込み (`r`)、書き込み (`w`) ができる。
  実行 (`x`) はできない。
- `r--`: 所有グループ (ここでは robot) が読み込みできる。
- `r--`: その他のユーザが読み込みできる。

という意味。`chmod 744`というのは、`-rwxr--r--`に権限を変えるコマンドのこと。
なんで `7` なのかっていうと、`rwx` をビット列に見立てて `111`、
`7`。`4` も同じ理由で、`r--` = `100` = `4`。
`744` の意味は左から、ユーザ、所有グループ、その他のユーザの意味。

実行例
```
$ chmod 744 helloworld
$ ls -l
total 4
-rwxr--r-- 1 robot robot 41 Mar  4 09:13 helloworld
```

ちなみに `chmod 644` とすれば、`-rw-r--r--` に戻る。