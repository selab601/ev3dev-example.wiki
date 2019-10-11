# Python

初めて python 学ぶ人のための、python の文法に関して C との対比例の列挙。
多分この例見ればプログラムは書けると思う。
細かいことは書いてないので、そこ知りたかったら自分で調べてください。
大体 C と一緒。

##  プログラムの作成、実行

C
```
$ gcc prog.c -o prog
$ ./prog
```

Python
```
$ python3 prog
```

## main 関数

C
```C
int main(void){
	printf("Hello world");
}
```

Python
```python
# 明示的な main 関数はないので直接書く
print("Hellow world")
```

## コメント

C
```C
/* これはコメント */
```

Python
```python
# これはコメント
```

## 数、文字、特殊な要素

C
```C
1;
1.1;
'c'
"char*"
NULL
```

Python
```python
1
1.1
'string'
"string"
True
False
None
```

## 変数

C
```C
int a = 1;
int b = 2;
int c = a + b;

float a = 1.1;
float b = 2.2;
float c = a - b;
```

Python
```python
# 型名はいらない
# 代入する値で型は決まる
# 下の例なら int
a = 1
b = 2
c = a + b

# 下の例なら float
a = 1.1
b = 2.2
c = a + b
```


## 関数

C
```C
int f(int x, int y);

int f(int x, int y)
{
	int z = x + y;
	return z / 2;
}

int main(void)
{
	f(3, 4);
}
```

Python
```python
# 引数宣言の後にコロン必須 (波括弧は要らない)
def f(x, y):
	z = x + y
	return z // 2

f(3, 4);
```

## 四則演算

C
```C
2 + 1 == 3;
3 - 2 == 1;
4 * 3 == 12;
5 / 4 == 1;
6 % 5 == 1;
```

Python
```python
# 除算を除いて C と一緒
2 + 1 == 3
3 - 2 == 1
4 * 3 == 12
5 / 4 <= 1.25 # 余りなし
6 // 5 == 1 # 余りあり
7 % 6 == 1
```

## 比較

C
```C
1 + 2 == 3;
1 + 2 != 4;
1 + 2 < 5;
1 + 2 <= 4;
1 + 2 >= 0;
```

Python
```python
1 + 2 == 3
1 + 2 != 4
1 + 2 < 5
1 + 2 <= 4
1 + 2 >= 4
```

## if

C
```C
if (a < b) {
	printf("small\n");
else if (a == b) {
	printf("same\n");
else {
	printf("large\n");
}
```

Python
```python
# 条件式にカッコは要らない
# 条件式の後にコロン必須
# インデント (字下げ) は必須
# インデントは揃えること
if a < b:
	print("small")
elif a == b:
	print("same")
else:
	print("large")
```

## while

C
```C
while (a < b) {
	printf("small\n");
	a++;
}

while (1) {
	printf("never ends\n");
}
```

Python
```python
# 条件式の後にコロン必須
while a < b:
	print("small")
	a = a + 1 # a++ はない

while True:
	print("never ends")
```

## AND、OR

C
```C
a && b;
c || d;
```

Python
```python
a and b;
c or d;
```


## include

C
```C
#include <stdio.h>
```

Python
```python
import os # os モジュール内の全て (関数, 変数, 定数, ...) をファイルに取り込む
from os import getcwd # os モジュールから、getcwd 関数のみ取り込む
import ev3dev2.motor as m # モジュールに別名を与える

# カレントディレクトリを表示する
print(os.getcwd())
print(getcwd())

# 別名でモジュール名を参照する
# ev3dev.motor.list_motors() と同義
m.list_motors()
```
