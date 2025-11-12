# 02. 基本文法

Pythonの基本的な文法を学びます。変数、入出力、コメント、演算子など、プログラミングの基礎となる要素を理解しましょう。

## 📦 変数とは

変数は「データを入れる箱」のようなものです。

### 変数の基本

```python
# 変数に値を代入
name = "太郎"
age = 20
height = 170.5

# 変数の値を表示
print(name)    # 太郎
print(age)     # 20
print(height)  # 170.5
```

### 変数名のルール

✅ **OK**な変数名:
- `name`、`age`、`user_name`
- `name1`、`data2`
- `_private_var`

❌ **NG**な変数名:
- `1name` （数字から始まる）
- `user-name` （ハイフンは使えない）
- `for`、`if` （予約語は使えない）

### 命名規則（スタイルガイド）

```python
# スネークケース（Pythonの標準）
user_name = "太郎"
total_price = 1000

# わかりやすい変数名をつける
# 良い例
student_count = 30
# 悪い例
x = 30  # 何を表しているかわからない
```

## 💬 コメント

コードに説明を書くための機能です。プログラムの実行には影響しません。

```python
# これは1行コメントです
print("Hello")  # 行の途中からもコメントできます

"""
これは
複数行
コメントです
"""

'''
シングルクォート3つでも
複数行コメントが書けます
'''
```

## 🖨️ 出力（print関数）

### 基本的な使い方

```python
# 基本的な出力
print("こんにちは")

# 複数の値を出力
print("名前:", "太郎", "年齢:", 20)
# 出力: 名前: 太郎 年齢: 20

# セパレータの指定
print("りんご", "バナナ", "みかん", sep=", ")
# 出力: りんご, バナナ, みかん

# 改行なし
print("Hello", end=" ")
print("World")
# 出力: Hello World
```

### 変数の出力

```python
name = "太郎"
age = 20

# 方法1: カンマで区切る
print("名前:", name, "年齢:", age)

# 方法2: 文字列の連結
print("名前:" + name + " 年齢:" + str(age))

# 方法3: f-string（推奨）
print(f"名前: {name} 年齢: {age}")
```

## 📥 入力（input関数）

ユーザーからの入力を受け取ります。

```python
# 基本的な使い方
name = input("あなたの名前は? ")
print(f"こんにちは、{name}さん！")

# 数値として受け取る
age = int(input("年齢を入力してください: "))
print(f"あなたは{age}歳ですね")

# 浮動小数点数として受け取る
height = float(input("身長を入力してください(cm): "))
print(f"身長は{height}cmですね")
```

## ➕ 演算子

### 算術演算子

```python
# 加算
result = 10 + 5  # 15

# 減算
result = 10 - 5  # 5

# 乗算
result = 10 * 5  # 50

# 除算
result = 10 / 3  # 3.3333...

# 整数除算（商）
result = 10 // 3  # 3

# 剰余（余り）
result = 10 % 3  # 1

# べき乗
result = 2 ** 3  # 8（2の3乗）
```

### 比較演算子

```python
# 等しい
10 == 10  # True
10 == 5   # False

# 等しくない
10 != 5   # True

# より大きい
10 > 5    # True

# 以上
10 >= 10  # True

# より小さい
5 < 10    # True

# 以下
5 <= 10   # True
```

### 論理演算子

```python
# and（かつ）
True and True   # True
True and False  # False

# or（または）
True or False   # True
False or False  # False

# not（否定）
not True        # False
not False       # True

# 実用例
age = 25
is_student = True

if age >= 18 and is_student:
    print("大学生かもしれません")
```

### 代入演算子

```python
# 基本的な代入
x = 10

# 加算代入
x += 5   # x = x + 5 と同じ（x は 15）

# 減算代入
x -= 3   # x = x - 3 と同じ（x は 12）

# 乗算代入
x *= 2   # x = x * 2 と同じ（x は 24）

# 除算代入
x /= 4   # x = x / 4 と同じ（x は 6.0）
```

## 📝 実践例題

### 例題1: 計算機

```python
# 2つの数値を入力して、四則演算の結果を表示
a = float(input("1つ目の数値: "))
b = float(input("2つ目の数値: "))

print(f"{a} + {b} = {a + b}")
print(f"{a} - {b} = {a - b}")
print(f"{a} × {b} = {a * b}")
print(f"{a} ÷ {b} = {a / b}")
```

### 例題2: BMI計算

```python
# BMI = 体重(kg) ÷ 身長(m)の2乗
weight = float(input("体重を入力してください(kg): "))
height = float(input("身長を入力してください(cm): "))

# cmをmに変換
height_m = height / 100

# BMIを計算
bmi = weight / (height_m ** 2)

print(f"あなたのBMIは {bmi:.2f} です")
```

## 📝 練習問題

### 問題1
自己紹介プログラムを作成してください。名前、年齢、好きな食べ物を入力し、表示するプログラムです。

```python
# ここにコードを書いてください
```

### 問題2
2つの数値を入力し、その和、差、積、商を計算して表示するプログラムを作成してください。

### 問題3
円の半径を入力し、円周と面積を計算するプログラムを作成してください。
- 円周 = 2 × π × 半径
- 面積 = π × 半径²
- π は 3.14 として計算してください

## 🎯 このセクションで学んだこと

- ✅ 変数の宣言と使い方
- ✅ コメントの書き方
- ✅ print()関数での出力
- ✅ input()関数での入力
- ✅ 各種演算子の使い方
- ✅ f-string を使った文字列フォーマット

## ➡️ 次のステップ

基本文法を理解したら、次は **[03_データ型](../03_データ型/)** に進みましょう！
