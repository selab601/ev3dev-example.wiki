# Motor

モータの写真は [ここ](https://afrel-shop.com/shopbrand/ct126/) 見て

## 大まかな話

EV3 の追加パーツの1つにモータがある。
モータには2つの種類があり、サーボモータ L とサーボモーター M の2つがある。
ここではその2つのモータの動かし方の話。

それぞれのモータの特徴は、L は大きくて力強いけど、動きが遅い、
逆に M は小さくて力が弱いけど、動きが早い。
やりたい事に合わせてモータを選ぶ事になる。

どちらのモータも本体ボタン側のポート (A B C D とアルファベットが割りふってある方) に刺して使う。
間違ってセンサポート (1 2 3 4 と数字が割りふってある方) に刺しても使えない。

モータの基本機能は2つ

1. 回る
2. どれくらい回ったか伝える

基本的には上2つだけど、プログラム書くときは回転角度やモータのパワー
(モータが出せる範囲で) を指定する。
これ以外のことをしたい場合はこの2つを組み合わせてプログラムを書く。

## サーボモータ L

大きなモータ、力強いけど遅いやつ。手始めに、1周回るだけのプログラムを書く。
モータはモータポート A に刺しておく。
以下のプログラムは、 [対話環境](Interactive-python) で試すこともできる。
その場合は1行目の `#!/usr/bin/python3` は要らない。
```python
#!/usr/bin/python3

# モジュールから必要な関数、定数の読み込み
from ev3dev2.motor import LargeMotor, SpeedPercent, OUTPUT_A
m = LargeMotor(OUTPUT_A) # モータの取得
speed = SpeedPercent(5) # モータを回す速度 (モータの最高速度の5%) を指定
m.on_for_rotations(speed, 1) # 1回だけ回す
```
またモータにはブレーキ機能がついている。ブレーキを on にすると、モータが止まるときに
惰性で動くのを止めることができる。デフォルトでは on になっている。
モータを止める際にブレーキを使わないようにするには `on_for_rotations(speed, 1, break=False)`
のようにする。

角度を指定して回すには `LargeMotor.on_for_degrees()` メソッドを使い、
どれだけ回ったか調べるには `LargeMotor.position` メンバ変数から取得する。
`position` を0にするには、`LargeMotor.reset()` メソッドを使う。
```python
m = LargeMotor(OUTPUT_A)
m.on_for_degrees(
print(m.position)
m.reset()
print(m.position)
```


## サーボモータ M

小さいモータ、力は弱いけど早いやつ。L のとき同様、1周回って止まるプログラムを書く。
`LargeMotor` の部分が `MediumMotor` に変わっただけ。
```python
#!/usr/bin/python3

# モジュールから必要な関数、定数の読み込み
from ev3dev2.motor import MediumMotor, SpeedPercent, OUTPUT_A
m = LargeMotor(OUTPUT_A)
speed = SpeedPercent(5)
m.on_for_rotations(speed, 1)
```

その他の操作も `LargeMotor` クラスと同様なので省略。


## 簡易モータライブラリリファレンス

以下 `ev3dev2.motor` モジュール内の機能の説明。使うには `import ev3dev2.motor`
としてモジュール全体を取り込むか、`from ev3dev2.motor import OUTPUT_A` のように指定する
(前者の場合、機能を使うときには `ev3dev2.motor.OUTPUT_A` のように完全名を指定する)。

より多くのことを知りたい場合は
[公式のリファレンス](https://python-ev3dev.readthedocs.io/en/ev3dev-stretch/motors.html)
を参考にしてほしい。

### address

`OUTPUT_A`

`OUTPUT_B`

`OUTPUT_C`

`OUTPUT_D`

モータポートのアドレスを表す定数。

### LargeMotor

`LargeMotor(address)`

サーボモータ L を制御するクラス。 `address` には [address](#address)
の定数を指定する。

### MediumMotor

`MediumMotor(address)`

サーボモータ M を制御するクラス。 `address` には [address](#address)
の定数を指定する。

### speed

`SpeedPercent(percent)`

`SpeedRPS(rotations_per_sec)`

`SpeedDPS(degrees_per_sec)`

モータの回すスピードを表すクラス。
上から順に、パーセントで指定する方法、秒あたりの回転数で指定する方法、
秒あたりの回転角度で指定する方法になる。

### on()

`Motor.on(speed, break=True)`

`Motor.on_for_rotations(speed, rotations, break=True)`

`Motor.on_for_degrees(speed, degrees, break=True)`

`Motor.on_for_seconds(speed, seconds, break=True)`

`on()` メソッドは `speed` の速度で回り続ける (他の方法で止めない限り止まらない)。
`break` はモータを止める際にブレーキをかけるかどうか指定する。

`on_for_rotations()` は回る回数を `rotations` 周で指定、
`on_for_degrees()` は回る角度を `degrees` 度で指定、
`on_for_seconds()` は回る時間を `seconds` 秒で指定。

### polarity

`Motor.polarity`

`Motor.POLARITY_NORMAL`

`Motor.POLARITY_INVERSE`

モータの回る向きを指定する。`Motor.POLARITY_NORMAL` と
`Motor.POLARITY_INVERSE` が指定できる。`Motor.POLARITY_INVERSE` の回る方向は、
`Motor.POLARITY_NORMAL` の逆方向。

### speed

`speed`

`max_speed`



上から順に、モータの動いている速度 `speed`、モータの最高速度 `max_speed` を表す。



### run()

`run_forever()`

`run_to_abs_pos()`

`run_to_rel_pos()`

`speed_sp`

`speed_sp` はモータの回す速度を指定する。`speed_sp` の値は、速度指定に使われる。