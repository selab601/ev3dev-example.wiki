# Controller

ev3dev からコントローラを使う

## evdev の概略

ev3dev からコントローラを使うために [evdev](https://en.wikipedia.org/wiki/Evdev)
と呼ばれる Linux に備わる機能を使う。
evdev はイベントデバイスを操作するための包括的な操作を持つ。
イベントデバイスとは具体的にマウス、キーボード、ゲームパッドなどを指し、
ボタンが押された、離されたなどの情報をイベントとして発生する。

python から evdev を使うためには、
[python-evdev](https://python-evdev.readthedocs.io/en/latest/index.html)
モジュールを取り込む。以下の例は、 evdev が提供するイベントデバイスの一覧を名前と、
イベントデバイスのファイルパスを併せて表示する。

```python
#!/usr/bin/python3
import evdev

for i in evdev.list_devices():
    print(i, evdev.InputDevice(i).name)
```

## イベントについて

イベントには 「A ボタン」、「B ボタン」というように、
イベントの発生源を区別できるようにイベントコードというものが存在する。
またイベントコードとは別に「ボタンを押した」、「スティックを傾けた」というように
イベントの種類を識別するためのイベントタイプというものを持つ。
さらに「押した」、「離した」のような情報を表すために、
イベントコードやイベントタイプとは別に値を保持する。

すなわち、上記をまとめると次のような C 言語の構造体がある (python
からこの構造体を直接操作するわけではないが参考までに)。

```C
struct input_event {
    struct timeval time;
    __u16 type;
    __u16 code;
    __s32 value;
};
```

### イベントの取得と識別

python の `evdev` モジュールに含まれる
`evdev.ecodes.ecodes` には全てのイベントコードが格納されている。
次の例を入力すると全てのイベントコードの名前とその値を表示する。

```python
#!/usr/bin/python3
import evdev

for i in evdev.ecodes.ecodes.items():
    print(i)
```

実際のイベントデバイスは evdev が認識するイベントコードの一部を発生させる。
次のコードではあるイベントデバイスが発生するキー押下イベントのイベントコードと、
その時の値を表示する。

```python
#!/usr/bin/python3
from evdev import InputDevice
from evdev.ecodes import EV_KEY, keys

id = InputDevice('/dev/input/event2')
for i in id.read_loop():
    if i.type == EV_KEY:
        print(keys[i.code], i.value)
```

以上のプログラムを応用して、`BTN_A` が押されたときに、`Hello` と出力し、
`BTN_B` が押されたときに、`Good Bye` と表示して終了するプログラムが次の通りである。

```python
#!/usr/bin/python3
from evdev import InputDevice
from evdev.ecodes import EV_KEY, BTN_A, BTN_B

id = InputDevice('/dev/input/event2')
for i in id.read_loop():
    if i.type == EV_KEY:
        if i.code == BTN_A:
       	    print("Hello")
       	elif i.code == BTN_B:
	    print("Good Bye")
	    break;
```

## 簡易 python-evdev リファレンス

簡易版の python-evdev モジュールのリファレンスを以下に載せる。詳細は
[公式ページ](https://python-evdev.readthedocs.io/en/latest/apidoc.html)
を参考にしてほしい。また同サイトには
[チュートリアル](https://python-evdev.readthedocs.io/en/latest/tutorial.html)
も掲載されている。

### list_devices()

`evdev.list_devices()`

イベントデバイスのパスのリストを返す。要素を [InputDevice](#InputDevice) に渡すことで、
そのパスが指すイベントデバイスを取得することができる。

### InputDevice

`InputDevice(path)`

入力となるイベントデバイスを示すクラス。`path` にイベントデバイスのパス
(例. `/dev/input/event0`) を渡すことでそのイベントデバイスを取得できる。

### InputDevice.name

`InputDevice.name`

人可読なイベントデバイスの名前を表す。

### InputDevice.read_loop()

`InputDevice.read_loop()`

イベントデバイスからイベントを読み出す。用途としては for ループに与えるリストとして使う。
例えば次のようになる。

```python
for e in id.read_loop():
...
```

ここで、`e` には読み込まれたイベント (evdev.InputEvent クラス) が格納される。

### InputEvent

`InputEvent`

イベントを表すクラス。[read_loop()](#InputDevice.read_loop())
のイベントリストから取得するのが普通。

### InputEvent.type

`InputEvent.type`

イベントを発生元の種類 (ボタン、アナログスティック、十字キーなど) を表す。

### InputEvent.code

`InputEvent.code`

イベントの発生源の識別コード (A ボタン、B ボタン、C ボタンなど) を表す。

### InputEvent.value

`InputEvent.value`

イベントの持つ付加情報 (押された、離された、10度傾けたなど) を表す。

### ecodes.keys

`evdev.ecodes.keys`

イベントコード (数値) に対するコードの名前 (文字列) を持つ。
得られたイベントのイベントコードがどのような名前を持つか調べるには次のようにできる。

```python
print(evdev.ecodes.keys[e.code])
```

### evdev.ecodes.BTN_*

`evdev.ecodes.BTN_A`

`evdev.ecodes.BTN_B`

`evdev.ecodes.BTN_TL`

...

イベントコードを表す定数。例えば次のように `InputEvent.code`
と比較することでボタンの種類の判定ができる。

```python
e.code == evdev.ecodes.BTN_A
```

### evdev.ecodes.EV_*

`evdev.ecodes.EV_KEY`

`evdev.ecodes.EV_ABS`

`EV_KEY` はイベントの種類がボタンやキーによるものであることを示す。
`EV_ABS` はイベントの種類がスティックのようにある定位置からのものであることを示す。
例えば次のように `InputEvent.type` と比較することでイベントの種類の判定ができる。

```python
e.type == evdev.ecodes.EV_KEY
```

