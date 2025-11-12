# 05. 関数

関数を使うことで、コードを再利用可能な部品に分割できます。プログラムの構造が整理され、読みやすく保守しやすくなります。

## 🎯 関数とは

関数は、特定の処理をまとめたコードのブロックです。必要な時に何度でも呼び出すことができます。

### 関数を使うメリット

1. **コードの再利用**: 同じ処理を何度も書かなくて済む
2. **保守性の向上**: 修正が一箇所で済む
3. **可読性の向上**: 処理の意図が明確になる
4. **テストしやすい**: 個別の機能をテストできる

## 📝 関数の基本

### 関数の定義と呼び出し

```python
# 基本的な関数の定義
def greet():
    """挨拶をする関数"""
    print("こんにちは！")

# 関数の呼び出し
greet()  # "こんにちは！"
```

### 引数を持つ関数

```python
# 引数を1つ持つ関数
def greet_person(name):
    """指定された名前で挨拶する"""
    print(f"こんにちは、{name}さん！")

greet_person("太郎")  # "こんにちは、太郎さん！"

# 複数の引数を持つ関数
def add(a, b):
    """2つの数を足す"""
    result = a + b
    print(f"{a} + {b} = {result}")

add(5, 3)  # "5 + 3 = 8"
```

### 戻り値を持つ関数

```python
# return文で値を返す
def add(a, b):
    """2つの数を足して結果を返す"""
    return a + b

result = add(5, 3)
print(result)  # 8

# 複数の値を返す（タプルとして返される）
def calculate(a, b):
    """四則演算の結果を返す"""
    return a + b, a - b, a * b, a / b

sum_result, diff, prod, quot = calculate(10, 5)
print(f"和: {sum_result}, 差: {diff}, 積: {prod}, 商: {quot}")
```

### デフォルト引数

```python
# 引数にデフォルト値を設定
def greet(name, greeting="こんにちは"):
    """挨拶をする（デフォルトは「こんにちは」）"""
    print(f"{greeting}、{name}さん！")

greet("太郎")              # "こんにちは、太郎さん！"
greet("花子", "おはよう")   # "おはよう、花子さん！"
```

### キーワード引数

```python
def introduce(name, age, city):
    """自己紹介する"""
    print(f"私は{name}です。{age}歳で、{city}に住んでいます。")

# 位置引数
introduce("太郎", 25, "東京")

# キーワード引数（順序を変えてもOK）
introduce(age=25, city="東京", name="太郎")

# 混在も可能（位置引数が先）
introduce("太郎", city="東京", age=25)
```

## 🔧 様々な引数の形式

### 可変長引数（*args）

```python
# 任意の数の引数を受け取る
def sum_all(*numbers):
    """すべての引数の合計を返す"""
    total = 0
    for num in numbers:
        total += num
    return total

print(sum_all(1, 2, 3))        # 6
print(sum_all(1, 2, 3, 4, 5))  # 15
```

### キーワード可変長引数（**kwargs）

```python
# 任意の数のキーワード引数を受け取る
def print_info(**info):
    """辞書形式で情報を表示"""
    for key, value in info.items():
        print(f"{key}: {value}")

print_info(name="太郎", age=25, city="東京")
# name: 太郎
# age: 25
# city: 東京
```

### すべての組み合わせ

```python
def complex_function(a, b=10, *args, **kwargs):
    """様々な引数を受け取る関数"""
    print(f"a: {a}")
    print(f"b: {b}")
    print(f"追加の位置引数: {args}")
    print(f"キーワード引数: {kwargs}")

complex_function(1, 2, 3, 4, x=5, y=6)
# a: 1
# b: 2
# 追加の位置引数: (3, 4)
# キーワード引数: {'x': 5, 'y': 6}
```

## 📊 スコープ（変数の有効範囲）

### ローカル変数とグローバル変数

```python
# グローバル変数
global_var = "グローバル"

def my_function():
    # ローカル変数
    local_var = "ローカル"
    print(global_var)  # グローバル変数にアクセス可能
    print(local_var)

my_function()
print(global_var)  # OK
# print(local_var)  # エラー！ローカル変数は関数外でアクセス不可
```

### global キーワード

```python
count = 0

def increment():
    global count  # グローバル変数を変更する宣言
    count += 1

increment()
print(count)  # 1

increment()
print(count)  # 2
```

## 🎨 ラムダ式（無名関数）

### ラムダ式の基本

```python
# 通常の関数
def square(x):
    return x ** 2

# ラムダ式（同じ処理）
square_lambda = lambda x: x ** 2

print(square(5))         # 25
print(square_lambda(5))  # 25
```

### ラムダ式の実用例

```python
# リストのソート
students = [
    {"name": "太郎", "score": 85},
    {"name": "花子", "score": 92},
    {"name": "次郎", "score": 78}
]

# スコアでソート
sorted_students = sorted(students, key=lambda s: s["score"])
print(sorted_students)

# map関数と組み合わせ
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# filter関数と組み合わせ
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(even_numbers)  # [2, 4]
```

## 📚 高度な関数の使い方

### 関数をネストする

```python
def outer():
    """外側の関数"""
    x = 10

    def inner():
        """内側の関数"""
        print(f"x = {x}")

    inner()

outer()  # "x = 10"
```

### 関数を返す関数

```python
def make_multiplier(n):
    """n倍する関数を返す"""
    def multiplier(x):
        return x * n
    return multiplier

# 2倍する関数を作成
times_2 = make_multiplier(2)
print(times_2(5))  # 10

# 3倍する関数を作成
times_3 = make_multiplier(3)
print(times_3(5))  # 15
```

### デコレータの基本

```python
def my_decorator(func):
    """関数を装飾するデコレータ"""
    def wrapper():
        print("関数の前に実行")
        func()
        print("関数の後に実行")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
# 出力:
# 関数の前に実行
# Hello!
# 関数の後に実行
```

## 📝 実践例題

### 例題1: 温度変換関数

```python
def celsius_to_fahrenheit(celsius):
    """摂氏を華氏に変換"""
    return (celsius * 9/5) + 32

def fahrenheit_to_celsius(fahrenheit):
    """華氏を摂氏に変換"""
    return (fahrenheit - 32) * 5/9

# 使用例
print(f"25°C = {celsius_to_fahrenheit(25):.1f}°F")
print(f"77°F = {fahrenheit_to_celsius(77):.1f}°C")
```

### 例題2: リストの統計関数

```python
def calculate_stats(numbers):
    """リストの統計情報を返す"""
    if not numbers:
        return None

    total = sum(numbers)
    count = len(numbers)
    average = total / count
    minimum = min(numbers)
    maximum = max(numbers)

    return {
        "合計": total,
        "平均": average,
        "最小": minimum,
        "最大": maximum,
        "個数": count
    }

# 使用例
data = [85, 92, 78, 95, 88]
stats = calculate_stats(data)

for key, value in stats.items():
    print(f"{key}: {value}")
```

### 例題3: パスワードチェッカー

```python
def check_password(password):
    """パスワードの強度をチェック"""
    if len(password) < 8:
        return "弱い: 8文字以上にしてください"

    has_digit = any(c.isdigit() for c in password)
    has_upper = any(c.isupper() for c in password)
    has_lower = any(c.islower() for c in password)

    if has_digit and has_upper and has_lower:
        return "強い: 安全なパスワードです"
    elif has_digit or has_upper or has_lower:
        return "普通: より複雑にすることを推奨"
    else:
        return "弱い: 数字と大小文字を含めてください"

# 使用例
passwords = ["pass", "Password1", "mypassword", "MyP@ssw0rd"]
for pwd in passwords:
    print(f"{pwd}: {check_password(pwd)}")
```

### 例題4: 再帰関数

```python
def factorial(n):
    """階乗を計算（再帰）"""
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(f"5! = {factorial(5)}")  # 120

def fibonacci(n):
    """フィボナッチ数列のn番目を返す"""
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

# フィボナッチ数列の最初の10個
print("フィボナッチ数列:")
for i in range(10):
    print(fibonacci(i), end=" ")
print()
```

## 📝 練習問題

### 問題1: 偶数判定関数
整数を受け取り、偶数ならTrue、奇数ならFalseを返す関数を作成してください。

### 問題2: リストの最大値
数値のリストを受け取り、最大値を返す関数を作成してください。
（組み込み関数のmax()を使わずに実装してください）

### 問題3: 文字列の逆転
文字列を受け取り、逆順にした文字列を返す関数を作成してください。

### 問題4: 素数判定
整数nを受け取り、素数ならTrue、そうでなければFalseを返す関数を作成してください。

### 問題5: FizzBuzz関数
整数nを受け取り、FizzBuzzのルールに従った文字列を返す関数を作成してください。
- 3の倍数: "Fizz"
- 5の倍数: "Buzz"
- 両方の倍数: "FizzBuzz"
- それ以外: 数値を文字列で返す

### 問題6: 累乗計算
底(base)と指数(exponent)を受け取り、累乗を計算する関数を作成してください。
（`**`演算子を使わずに、ループで実装してください）

## 📖 ドキュメンテーション

### docstring（ドキュメント文字列）

```python
def calculate_area(radius):
    """
    円の面積を計算する

    Args:
        radius (float): 円の半径

    Returns:
        float: 円の面積

    Examples:
        >>> calculate_area(5)
        78.53981633974483
    """
    import math
    return math.pi * radius ** 2

# docstringを表示
print(calculate_area.__doc__)
help(calculate_area)
```

## 🎯 このセクションで学んだこと

- ✅ 関数の定義と呼び出し
- ✅ 引数と戻り値の使い方
- ✅ デフォルト引数とキーワード引数
- ✅ 可変長引数（*args、**kwargs）
- ✅ スコープ（ローカル変数とグローバル変数）
- ✅ ラムダ式の使い方
- ✅ 再帰関数
- ✅ docstringの書き方

## 🎉 基礎編の完了

おめでとうございます！基礎編をすべて学習しました。

次は **[02_中級編](../../02_中級編/)** に進んで、より実践的な技術を学びましょう！
