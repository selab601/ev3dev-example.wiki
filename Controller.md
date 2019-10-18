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

## イベントコード

evdev には 「A ボタン」、「B ボタン」というように、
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
import evdev

id = evdev.InputDevice('/dev/input/event2')
for i in id.read_loop():
    print(i)
```