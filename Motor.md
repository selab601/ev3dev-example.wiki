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

