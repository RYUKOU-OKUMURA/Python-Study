# 04. 制御構造

プログラムの流れを制御する方法を学びます。条件分岐や繰り返し処理を使うことで、より複雑なプログラムが書けるようになります。

## 🔀 条件分岐（if文）

### if文の基本

```python
# 基本的なif文
age = 20

if age >= 18:
    print("成人です")
```

### if-else文

```python
age = 15

if age >= 18:
    print("成人です")
else:
    print("未成年です")
```

### if-elif-else文

```python
score = 75

if score >= 90:
    print("優秀です！")
elif score >= 70:
    print("良好です")
elif score >= 50:
    print("合格です")
else:
    print("不合格です")
```

### 複数条件の組み合わせ

```python
age = 25
has_license = True

# and（両方の条件を満たす）
if age >= 18 and has_license:
    print("運転できます")

# or（どちらかの条件を満たす）
weather = "雨"
if weather == "雨" or weather == "雪":
    print("傘が必要です")

# not（条件の否定）
is_weekend = False
if not is_weekend:
    print("平日です")
```

### ネストしたif文

```python
num = 10

if num > 0:
    if num % 2 == 0:
        print("正の偶数です")
    else:
        print("正の奇数です")
else:
    print("0以下の数です")
```

### 三項演算子

```python
# 簡潔な条件式
age = 20
status = "成人" if age >= 18 else "未成年"
print(status)  # "成人"

# 通常のif-else文と同等
if age >= 18:
    status = "成人"
else:
    status = "未成年"
```

## 🔁 繰り返し処理（forループ）

### forループの基本

```python
# リストの各要素に対してループ
fruits = ["りんご", "バナナ", "オレンジ"]
for fruit in fruits:
    print(fruit)

# 出力:
# りんご
# バナナ
# オレンジ
```

### range()関数を使ったループ

```python
# 0から4まで
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# 1から5まで
for i in range(1, 6):
    print(i)  # 1, 2, 3, 4, 5

# 0から10まで、2ずつ増加
for i in range(0, 11, 2):
    print(i)  # 0, 2, 4, 6, 8, 10

# 逆順
for i in range(5, 0, -1):
    print(i)  # 5, 4, 3, 2, 1
```

### enumerate()を使ったループ

```python
# インデックスと値の両方を取得
fruits = ["りんご", "バナナ", "オレンジ"]
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 出力:
# 0: りんご
# 1: バナナ
# 2: オレンジ

# 開始インデックスを指定
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}: {fruit}")
```

### 辞書のループ

```python
person = {"name": "太郎", "age": 25, "city": "東京"}

# キーのみ
for key in person:
    print(key)

# 値のみ
for value in person.values():
    print(value)

# キーと値の両方
for key, value in person.items():
    print(f"{key}: {value}")
```

### リスト内包表記

```python
# 基本的なリスト内包表記
numbers = [1, 2, 3, 4, 5]
squares = [n ** 2 for n in numbers]
print(squares)  # [1, 4, 9, 16, 25]

# 条件付きリスト内包表記
even_numbers = [n for n in numbers if n % 2 == 0]
print(even_numbers)  # [2, 4]

# 通常のforループと同等
squares = []
for n in numbers:
    squares.append(n ** 2)
```

## 🔄 繰り返し処理（whileループ）

### whileループの基本

```python
# 条件が真の間、繰り返す
count = 0
while count < 5:
    print(count)
    count += 1
# 0, 1, 2, 3, 4
```

### 無限ループと break

```python
# 無限ループ（breakで抜ける）
count = 0
while True:
    print(count)
    count += 1
    if count >= 5:
        break
```

### ユーザー入力を使った例

```python
# 正しい入力があるまで繰り返す
while True:
    password = input("パスワードを入力してください: ")
    if password == "python123":
        print("ログイン成功！")
        break
    else:
        print("パスワードが違います。もう一度試してください。")
```

## 🛑 breakとcontinue

### break - ループを抜ける

```python
# 特定の条件でループを終了
for i in range(10):
    if i == 5:
        break
    print(i)
# 0, 1, 2, 3, 4

# リストから特定の要素を探す
numbers = [1, 3, 5, 7, 8, 9]
for num in numbers:
    if num % 2 == 0:
        print(f"最初の偶数: {num}")
        break
```

### continue - 次のループへ

```python
# 特定の条件をスキップ
for i in range(5):
    if i == 2:
        continue
    print(i)
# 0, 1, 3, 4

# 偶数だけを表示
for num in range(10):
    if num % 2 != 0:
        continue
    print(num)
# 0, 2, 4, 6, 8
```

### else句（forとwhile）

```python
# ループが正常に終了した場合にelseが実行される
for i in range(5):
    print(i)
else:
    print("ループが正常に終了しました")

# breakで抜けた場合はelseは実行されない
for i in range(5):
    if i == 3:
        break
    print(i)
else:
    print("この行は実行されません")
```

## 📝 実践例題

### 例題1: 九九の表

```python
# 九九の表を作成
for i in range(1, 10):
    for j in range(1, 10):
        print(f"{i * j:3}", end=" ")
    print()  # 改行
```

### 例題2: 素数判定

```python
def is_prime(n):
    """素数かどうかを判定する"""
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

# 1から20までの素数を表示
print("1から20までの素数:")
for num in range(1, 21):
    if is_prime(num):
        print(num, end=" ")
print()
```

### 例題3: 簡単なメニューシステム

```python
while True:
    print("\n=== メニュー ===")
    print("1. 挨拶する")
    print("2. 計算する")
    print("3. 終了")

    choice = input("選択してください (1-3): ")

    if choice == "1":
        name = input("お名前は? ")
        print(f"こんにちは、{name}さん！")
    elif choice == "2":
        num1 = float(input("1つ目の数: "))
        num2 = float(input("2つ目の数: "))
        print(f"合計: {num1 + num2}")
    elif choice == "3":
        print("プログラムを終了します")
        break
    else:
        print("無効な選択です")
```

### 例題4: FizzBuzz

```python
# FizzBuzz問題
# 1から100まで、3の倍数で"Fizz"、5の倍数で"Buzz"、
# 両方の倍数で"FizzBuzz"、それ以外は数字を表示

for i in range(1, 101):
    if i % 15 == 0:
        print("FizzBuzz")
    elif i % 3 == 0:
        print("Fizz")
    elif i % 5 == 0:
        print("Buzz")
    else:
        print(i)
```

### 例題5: パターン表示

```python
# 三角形のパターンを表示
n = 5
for i in range(1, n + 1):
    print("*" * i)

# 出力:
# *
# **
# ***
# ****
# *****

# ピラミッド
n = 5
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * (2 * i - 1))

# 出力:
#     *
#    ***
#   *****
#  *******
# *********
```

## 📝 練習問題

### 問題1: 成績判定
点数を入力し、以下の基準で評価を表示するプログラムを作成してください。
- 90点以上: A
- 80点以上: B
- 70点以上: C
- 60点以上: D
- 60点未満: F

### 問題2: 合計と平均
ユーザーが「終了」と入力するまで数値を入力し続け、入力された数値の合計と平均を表示するプログラムを作成してください。

### 問題3: 数当てゲーム
1から100までのランダムな数を生成し、ユーザーが当てるまで繰り返すゲームを作成してください。
（ヒント: `import random; target = random.randint(1, 100)`）

### 問題4: 文字列の反転
入力された文字列を逆順にして表示するプログラムを作成してください。
（例: "hello" → "olleh"）

### 問題5: 階乗の計算
正の整数nを入力し、n!（階乗）を計算するプログラムを作成してください。
（例: 5! = 5 × 4 × 3 × 2 × 1 = 120）

## 🎯 このセクションで学んだこと

- ✅ if文による条件分岐
- ✅ elif と else の使い方
- ✅ 複数条件の組み合わせ（and、or、not）
- ✅ forループによる繰り返し処理
- ✅ range()関数の使い方
- ✅ whileループの使い方
- ✅ break と continue の使い分け
- ✅ リスト内包表記
- ✅ ネストしたループ

## ➡️ 次のステップ

制御構造を理解したら、次は **[05_関数](../05_関数/)** に進みましょう！
