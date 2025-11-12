# 03. データ型

Pythonには様々なデータ型があります。それぞれの特徴を理解し、適切に使い分けられるようになりましょう。

## 📊 データ型の種類

| データ型 | 説明 | 例 |
|---------|------|-----|
| int | 整数 | 10, -5, 0 |
| float | 浮動小数点数 | 3.14, -0.5 |
| str | 文字列 | "Hello", '太郎' |
| bool | 真偽値 | True, False |
| list | リスト | [1, 2, 3] |
| tuple | タプル | (1, 2, 3) |
| dict | 辞書 | {"name": "太郎"} |
| set | 集合 | {1, 2, 3} |

## 🔢 数値型

### 整数型（int）

```python
# 整数の基本
num = 10
negative = -5
zero = 0

# 大きな数値も扱える
big_number = 1000000000000

# アンダースコアで読みやすく
readable = 1_000_000  # 1000000と同じ

# 型の確認
print(type(num))  # <class 'int'>
```

### 浮動小数点数型（float）

```python
# 小数の基本
pi = 3.14
temperature = -5.5

# 指数表記
scientific = 1.5e3  # 1500.0
small = 2.5e-2     # 0.025

# 型の確認
print(type(pi))  # <class 'float'>
```

### 型変換

```python
# int → float
x = 10
y = float(x)  # 10.0

# float → int（小数点以下切り捨て）
a = 3.14
b = int(a)    # 3

# str → int/float
num1 = int("100")    # 100
num2 = float("3.14") # 3.14

# int/float → str
text = str(123)  # "123"
```

## 📝 文字列型（str）

### 文字列の基本

```python
# シングルクォートとダブルクォート
text1 = 'Hello'
text2 = "World"

# 複数行の文字列
multi_line = """これは
複数行の
文字列です"""

# エスケープシーケンス
newline = "1行目\n2行目"  # 改行
tab = "タブ\t区切り"       # タブ
quote = "彼は\"こんにちは\"と言った"  # クォートを含む
```

### 文字列の操作

```python
text = "Python"

# 文字列の長さ
length = len(text)  # 6

# インデックスでアクセス（0から始まる）
first = text[0]   # 'P'
last = text[-1]   # 'n'

# スライス
slice1 = text[0:3]   # 'Pyt'
slice2 = text[2:]    # 'thon'
slice3 = text[:4]    # 'Pyth'
slice4 = text[::2]   # 'Pto'（2文字おき）

# 文字列の連結
greeting = "Hello" + " " + "World"  # "Hello World"

# 文字列の繰り返し
repeat = "Ha" * 3  # "HaHaHa"
```

### 便利な文字列メソッド

```python
text = "  Python Programming  "

# 大文字・小文字の変換
upper = text.upper()      # "  PYTHON PROGRAMMING  "
lower = text.lower()      # "  python programming  "
title = text.title()      # "  Python Programming  "

# 空白の削除
strip = text.strip()      # "Python Programming"
lstrip = text.lstrip()    # "Python Programming  "
rstrip = text.rstrip()    # "  Python Programming"

# 置換
replaced = text.replace("Python", "Java")

# 分割
words = "apple,banana,orange".split(",")
# ['apple', 'banana', 'orange']

# 結合
joined = "-".join(["2025", "01", "15"])  # "2025-01-15"

# 検索
text = "Hello World"
index = text.find("World")  # 6
exists = "World" in text    # True
```

### 文字列フォーマット

```python
name = "太郎"
age = 20

# f-string（Python 3.6以降、推奨）
message = f"私の名前は{name}で、{age}歳です"

# format()メソッド
message = "私の名前は{}で、{}歳です".format(name, age)

# 数値のフォーマット
pi = 3.14159
print(f"円周率: {pi:.2f}")  # 小数点以下2桁
```

## 📋 リスト（list）

リストは順序付きで変更可能なコレクションです。

### リストの基本

```python
# リストの作成
fruits = ["りんご", "バナナ", "オレンジ"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "Hello", 3.14, True]  # 異なる型も混在可能
empty = []  # 空のリスト

# リストの長さ
length = len(fruits)  # 3

# インデックスでアクセス
first = fruits[0]   # "りんご"
last = fruits[-1]   # "オレンジ"

# スライス
subset = numbers[1:4]  # [2, 3, 4]
```

### リストの操作

```python
fruits = ["りんご", "バナナ"]

# 要素の追加
fruits.append("オレンジ")      # 末尾に追加
fruits.insert(1, "いちご")     # 指定位置に挿入
# ["りんご", "いちご", "バナナ", "オレンジ"]

# 要素の削除
fruits.remove("バナナ")        # 値を指定して削除
last = fruits.pop()            # 末尾を削除して返す
del fruits[0]                  # インデックスで削除

# 要素の変更
fruits = ["りんご", "バナナ"]
fruits[0] = "メロン"
# ["メロン", "バナナ"]

# リストの連結
list1 = [1, 2, 3]
list2 = [4, 5, 6]
combined = list1 + list2  # [1, 2, 3, 4, 5, 6]

# リストの繰り返し
repeated = [0] * 5  # [0, 0, 0, 0, 0]
```

### 便利なリストメソッド

```python
numbers = [3, 1, 4, 1, 5, 9, 2]

# ソート
numbers.sort()              # リストを直接ソート
sorted_list = sorted(numbers)  # 新しいソート済みリストを返す

# 逆順
numbers.reverse()           # リストを直接逆順に
reversed_list = list(reversed(numbers))  # 新しい逆順リストを返す

# 要素の検索
index = numbers.index(4)    # 4の位置を返す
count = numbers.count(1)    # 1の出現回数を返す

# 要素の存在確認
exists = 5 in numbers       # True/False
```

## 🔒 タプル（tuple）

タプルは順序付きで**変更不可能**なコレクションです。

```python
# タプルの作成
coordinates = (10, 20)
person = ("太郎", 25, "東京")
single = (1,)  # 要素が1つの場合はカンマが必要
empty = ()

# アクセス（リストと同じ）
x = coordinates[0]  # 10
y = coordinates[1]  # 20

# タプルのアンパック
name, age, city = person
print(name)  # "太郎"

# タプルは変更できない
# coordinates[0] = 15  # エラー！

# タプルの用途: 変更されたくないデータ、関数の複数戻り値など
```

## 📖 辞書（dict）

辞書はキーと値のペアを格納するコレクションです。

### 辞書の基本

```python
# 辞書の作成
person = {
    "name": "太郎",
    "age": 25,
    "city": "東京"
}

# 値の取得
name = person["name"]          # "太郎"
age = person.get("age")        # 25
height = person.get("height", 170)  # キーがない場合のデフォルト値

# 値の追加・変更
person["email"] = "taro@example.com"  # 追加
person["age"] = 26                     # 変更

# 値の削除
del person["city"]
email = person.pop("email")  # 削除して値を返す
```

### 辞書の操作

```python
person = {"name": "太郎", "age": 25, "city": "東京"}

# キーの存在確認
exists = "name" in person  # True

# すべてのキーを取得
keys = person.keys()      # dict_keys(['name', 'age', 'city'])

# すべての値を取得
values = person.values()  # dict_values(['太郎', 25, '東京'])

# すべてのペアを取得
items = person.items()    # dict_items([('name', '太郎'), ...])

# 辞書のループ
for key, value in person.items():
    print(f"{key}: {value}")
```

## 🎲 集合（set）

集合は順序なしで重複のないコレクションです。

```python
# 集合の作成
numbers = {1, 2, 3, 4, 5}
fruits = {"りんご", "バナナ", "オレンジ"}
empty = set()  # 空の集合（{}は空の辞書になる）

# 重複は自動的に削除される
numbers = {1, 2, 2, 3, 3, 3}  # {1, 2, 3}

# 要素の追加・削除
numbers.add(6)       # 追加
numbers.remove(1)    # 削除（存在しないとエラー）
numbers.discard(1)   # 削除（存在しなくてもOK）

# 集合演算
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

union = set1 | set2         # 和集合: {1, 2, 3, 4, 5, 6}
intersection = set1 & set2  # 積集合: {3, 4}
difference = set1 - set2    # 差集合: {1, 2}
```

## 📝 実践例題

### 例題1: 学生情報の管理

```python
# 辞書とリストを組み合わせた例
students = [
    {"name": "太郎", "age": 20, "score": 85},
    {"name": "花子", "age": 19, "score": 92},
    {"name": "次郎", "age": 21, "score": 78}
]

# 全学生の情報を表示
for student in students:
    print(f"{student['name']}さん（{student['age']}歳）: {student['score']}点")

# 平均点を計算
total = sum(s["score"] for s in students)
average = total / len(students)
print(f"平均点: {average:.1f}点")
```

### 例題2: 単語の出現回数

```python
text = "apple banana apple orange banana apple"
words = text.split()

# 辞書で単語の出現回数をカウント
word_count = {}
for word in words:
    if word in word_count:
        word_count[word] += 1
    else:
        word_count[word] = 1

print(word_count)
# {'apple': 3, 'banana': 2, 'orange': 1}
```

## 📝 練習問題

### 問題1
買い物リストを作成し、以下の操作を行ってください：
1. リストに3つの商品を追加
2. 2番目の商品を変更
3. 最後の商品を削除
4. 残りの商品を表示

### 問題2
学生の名前と点数を辞書で管理し、以下の情報を表示してください：
- 各学生の名前と点数
- 最高点
- 最低点
- 平均点

### 問題3
2つのリストから重複を除いた要素のリストを作成してください。
（集合を使うとシンプルに書けます）

```python
list1 = [1, 2, 3, 4, 5]
list2 = [4, 5, 6, 7, 8]
# 期待される結果: [1, 2, 3, 4, 5, 6, 7, 8]
```

## 🎯 このセクションで学んだこと

- ✅ 数値型（int、float）の使い方
- ✅ 文字列型の操作とメソッド
- ✅ リストの作成と操作
- ✅ タプルの特徴と使い方
- ✅ 辞書によるデータ管理
- ✅ 集合の操作と集合演算
- ✅ 型変換の方法

## ➡️ 次のステップ

データ型を理解したら、次は **[04_制御構造](../04_制御構造/)** に進みましょう！
