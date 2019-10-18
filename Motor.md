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

`Motor.address`

`OUTPUT_*` はモータポートのアドレスを表す定数。
`Motor.address` は現在取得中のモータのアドレスを返す。

### LargeMotor

`LargeMotor(address)`

サーボモータ L を制御するクラス。 `address` には [address](#address)
の定数を指定する。

### MediumMotor

`MediumMotor(address)`

サーボモータ M を制御するクラス。 `address` には [address](#address)
の定数を指定する。

### Speed

`SpeedPercent(percent)`

`SpeedRPS(rotations_per_sec)`

`SpeedDPS(degrees_per_sec)`

モータの速度を表すクラス。[on()](#Motor.on()) の速度指定 `speed` に使う。
`SpeedPercent()` はパーセントで表す方法、
`SpeedRPS` は秒あたりの回転数で指定する方法、
`SpeedDPS` は秒あたりの回転角度で指定する方法になる。


### Motor.on()

`Motor.on(speed, brake=True)`

`Motor.on_for_rotations(speed, rotations, brake=True)`

`Motor.on_for_degrees(speed, degrees, brake=True)`

`Motor.on_for_seconds(speed, seconds, brake=True)`

`on()` メソッドは `speed` の速度で回り続ける (他の方法で止めない限り止まらない)。
`brake` はモータを止める際にブレーキをかけるかどうか指定する。`False` を指定すると、
モータはある程度惰性で回りつづける。

`on_for_rotations()` は回る回数を `rotations` 周で指定、
`on_for_degrees()` は回る角度を `degrees` 度で指定、
`on_for_seconds()` は回る時間を `seconds` 秒で指定。

### Motor.run()

`Motor.run_forever(kwargs**)`

`Motor.run_to_abs_pos(kwargs**)`

`Motor.run_to_rel_pos(kwargs**)`

`kwargs**` には以下のパラメータが指定可能。[on()](#Motor.on())
に比べて細かい制御ができる。呼び出しは `run_forever(speed_sp = 10)` のようにする。
(指定しない場合は、前回の呼び出し時の値か、メンバ変数を直接設定した値が使われる)。

`run_forever()` は呼び出すと回りつづける、
`run_to_abs_pos()` は [position_sp](posion_sp) に到達するまで回りつづける、
`run_to_rel_pos()` は [posion](#Motor.position) + [position_sp](posion_sp)
に到達するまで回りつづける

#### speed_sp

モータの回す速度を指定する。'-max_speed` から `max_speed` の値を指定することができる。
。 `< 0` の値を指定すると、`> 0` とは反対方向に回る。
値の意味については [speed](#Motor.speed) を参考にすること。

#### polarity

`polarity`

`Motor.POLARITY_NORMAL`

`Motor.POLARITY_INVERSE`

モータの回る向きを指定する。`POLARITY_NORMAL` と
`POLARITY_INVERSE` が指定できる。`POLARITY_NORMAL` の場合回る方向は、モータのポートを自分から見て左側、白い部分が上になるようにして、時計回りに回る。`POLARITY_INVERSE` の回る方向は反時計回り。

#### stop_action

`stop_action`

`coast`

`brake`

`hold`

`coast` はモータの動力は止めるがモータの回転自体は惰性である程度回りつづける、
`brake` はモータの動力を止めモータの回転自体も即座に止める、
`hold` はモータの位置をその場に止めようとする (`stop` と違い外部からの力で回そうとしても抵抗する)。

#### ramp_{up,down}_sp

`ramp_up_sp`

`ramp_down_sp`


#### posion_sp

p



### Motor.count_per_rot

`Motor.count_per_rot`

モータが1回転するまでのモータの計測数。

### Motor.position



### Motor.speed

`Motor.speed`

`Motor.max_speed`

モータの現在の速度 `speed` と、モータの出せる最高速度 `max_speed` を表す。
具体的には秒あたりのモータの計測数を表す。 [count_per_rot](#Motor.count_per_rot) から
モータの秒あたりの回転数を算出できる。 例えば、 `max_speed / count_per_rot` はモータの
1秒あたりの最大回転数を表す。

