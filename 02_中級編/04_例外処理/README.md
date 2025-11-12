# 04. 例外処理

プログラムの実行中にエラーが発生することは避けられません。例外処理を適切に行うことで、エラーに対処し、プログラムを安定させることができます。

## ⚠️ 例外とは

例外は、プログラムの実行中に発生するエラーです。例外を適切に処理しないと、プログラムがクラッシュします。

### 例外が発生する例

```python
# ZeroDivisionError - ゼロ除算
result = 10 / 0

# TypeError - 型エラー
result = "10" + 5

# ValueError - 値エラー
number = int("abc")

# FileNotFoundError - ファイルが見つからない
with open('nonexistent.txt', 'r') as file:
    content = file.read()

# IndexError - インデックスエラー
numbers = [1, 2, 3]
print(numbers[10])

# KeyError - キーエラー
person = {"name": "太郎"}
print(person["age"])
```

## 🛡️ try-except文

### 基本的な例外処理

```python
# 基本的なtry-except
try:
    result = 10 / 0
except ZeroDivisionError:
    print("ゼロで割ることはできません")

# プログラムは続行される
print("プログラムは続きます")
```

### 複数の例外を処理

```python
# 方法1: 個別に処理
try:
    number = int(input("数値を入力: "))
    result = 10 / number
    print(f"結果: {result}")
except ValueError:
    print("数値を入力してください")
except ZeroDivisionError:
    print("ゼロで割ることはできません")

# 方法2: まとめて処理
try:
    number = int(input("数値を入力: "))
    result = 10 / number
except (ValueError, ZeroDivisionError):
    print("無効な入力です")
```

### 例外オブジェクトの取得

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"エラーが発生しました: {e}")
    print(f"エラーの型: {type(e)}")
```

### すべての例外をキャッチ

```python
try:
    # 何らかの処理
    result = risky_operation()
except Exception as e:
    print(f"予期しないエラー: {e}")

# 注意: すべての例外をキャッチするのは通常推奨されない
# 特定の例外を個別に処理する方が良い
```

## 🔄 else節とfinally節

### else節

```python
# try節が成功したときだけ実行される
try:
    number = int(input("数値を入力: "))
except ValueError:
    print("数値ではありません")
else:
    # 例外が発生しなかった場合のみ実行
    print(f"入力された数値: {number}")
```

### finally節

```python
# 例外の有無に関わらず必ず実行される
try:
    file = open('data.txt', 'r')
    content = file.read()
    print(content)
except FileNotFoundError:
    print("ファイルが見つかりません")
finally:
    # 必ず実行される（クリーンアップ処理）
    if 'file' in locals():
        file.close()
    print("処理完了")
```

### すべてを組み合わせた例

```python
def divide_numbers(a, b):
    """2つの数を割る"""
    try:
        result = a / b
    except ZeroDivisionError:
        print("ゼロで割ることはできません")
        return None
    except TypeError:
        print("数値を指定してください")
        return None
    else:
        # 例外が発生しなかった場合
        print("計算成功")
        return result
    finally:
        # 必ず実行される
        print("処理終了")

# 使用例
print(divide_numbers(10, 2))   # 5.0
print(divide_numbers(10, 0))   # None
print(divide_numbers(10, "2")) # None
```

## 🚨 例外の発生

### raiseによる例外の発生

```python
def withdraw(balance, amount):
    """出金処理"""
    if amount < 0:
        raise ValueError("出金額は正の数でなければなりません")
    if amount > balance:
        raise ValueError("残高不足です")
    return balance - amount

# 使用例
try:
    balance = 1000
    new_balance = withdraw(balance, 1500)
except ValueError as e:
    print(f"エラー: {e}")
```

### 例外の再発生

```python
def process_file(filename):
    """ファイルを処理"""
    try:
        with open(filename, 'r') as file:
            content = file.read()
            return content
    except FileNotFoundError:
        print(f"ログ: {filename} が見つかりません")
        raise  # 例外を再発生させる

# 使用例
try:
    process_file('nonexistent.txt')
except FileNotFoundError:
    print("ファイル処理に失敗しました")
```

## 🎨 カスタム例外

### カスタム例外の作成

```python
# カスタム例外クラス
class InvalidAgeError(Exception):
    """年齢が無効な場合の例外"""
    pass

class NegativeValueError(Exception):
    """負の値が指定された場合の例外"""
    def __init__(self, value, message="負の値は許可されていません"):
        self.value = value
        self.message = message
        super().__init__(self.message)

    def __str__(self):
        return f"{self.message}: {self.value}"

# 使用例
def set_age(age):
    """年齢を設定"""
    if age < 0:
        raise NegativeValueError(age, "年齢は負の値にできません")
    if age > 150:
        raise InvalidAgeError("年齢が無効です")
    return age

try:
    set_age(-5)
except NegativeValueError as e:
    print(e)
except InvalidAgeError as e:
    print(e)
```

## 📚 よく使う例外

| 例外 | 説明 | 例 |
|------|------|-----|
| Exception | すべての例外の基底クラス | - |
| ValueError | 値が不適切 | `int("abc")` |
| TypeError | 型が不適切 | `"10" + 5` |
| ZeroDivisionError | ゼロ除算 | `10 / 0` |
| FileNotFoundError | ファイルが見つからない | `open('x.txt')` |
| IndexError | インデックスが範囲外 | `[1,2][5]` |
| KeyError | キーが存在しない | `{}["key"]` |
| AttributeError | 属性が存在しない | `"text".non_existent()` |
| ImportError | モジュールのインポート失敗 | `import non_existent` |
| OSError | OS関連のエラー | ファイル操作失敗 |

## 📝 実践例題

### 例題1: 安全な入力取得

```python
def get_integer(prompt, min_value=None, max_value=None):
    """整数を安全に取得"""
    while True:
        try:
            value = int(input(prompt))

            # 範囲チェック
            if min_value is not None and value < min_value:
                print(f"{min_value}以上の値を入力してください")
                continue
            if max_value is not None and value > max_value:
                print(f"{max_value}以下の値を入力してください")
                continue

            return value
        except ValueError:
            print("整数を入力してください")

# 使用例
age = get_integer("年齢を入力: ", min_value=0, max_value=150)
print(f"年齢: {age}")
```

### 例題2: ファイル操作のエラーハンドリング

```python
def safe_read_file(filename):
    """ファイルを安全に読み込む"""
    try:
        with open(filename, 'r', encoding='utf-8') as file:
            return file.read()
    except FileNotFoundError:
        print(f"エラー: {filename} が見つかりません")
        return None
    except PermissionError:
        print(f"エラー: {filename} を読み込む権限がありません")
        return None
    except UnicodeDecodeError:
        print(f"エラー: {filename} のエンコーディングが正しくありません")
        return None
    except Exception as e:
        print(f"予期しないエラー: {e}")
        return None

def safe_write_file(filename, content):
    """ファイルに安全に書き込む"""
    try:
        with open(filename, 'w', encoding='utf-8') as file:
            file.write(content)
        return True
    except PermissionError:
        print(f"エラー: {filename} に書き込む権限がありません")
        return False
    except OSError as e:
        print(f"エラー: ファイル操作に失敗しました - {e}")
        return False

# 使用例
content = safe_read_file('data.txt')
if content:
    print(content)
```

### 例題3: データ検証クラス

```python
class ValidationError(Exception):
    """データ検証エラー"""
    pass

class User:
    """ユーザークラス"""

    def __init__(self, username, email, age):
        self.username = self._validate_username(username)
        self.email = self._validate_email(email)
        self.age = self._validate_age(age)

    def _validate_username(self, username):
        """ユーザー名の検証"""
        if not username:
            raise ValidationError("ユーザー名は必須です")
        if len(username) < 3:
            raise ValidationError("ユーザー名は3文字以上必要です")
        if not username.isalnum():
            raise ValidationError("ユーザー名は英数字のみです")
        return username

    def _validate_email(self, email):
        """メールアドレスの検証"""
        if not email or '@' not in email:
            raise ValidationError("有効なメールアドレスを入力してください")
        return email

    def _validate_age(self, age):
        """年齢の検証"""
        if not isinstance(age, int):
            raise ValidationError("年齢は整数でなければなりません")
        if age < 0 or age > 150:
            raise ValidationError("年齢は0〜150の範囲で入力してください")
        return age

    def __str__(self):
        return f"User({self.username}, {self.email}, {self.age})"

# 使用例
try:
    user1 = User("taro", "taro@example.com", 25)
    print(user1)

    user2 = User("ab", "invalid", -5)  # エラー
except ValidationError as e:
    print(f"検証エラー: {e}")
```

### 例題4: リトライ機能

```python
import time

def retry(max_attempts=3, delay=1):
    """リトライデコレータ"""
    def decorator(func):
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        print(f"最大試行回数に達しました: {e}")
                        raise
                    print(f"試行 {attempt} 失敗: {e}")
                    print(f"{delay}秒後に再試行します...")
                    time.sleep(delay)
        return wrapper
    return decorator

# 使用例
@retry(max_attempts=3, delay=2)
def unstable_operation():
    """不安定な操作をシミュレート"""
    import random
    if random.random() < 0.7:  # 70%の確率で失敗
        raise ConnectionError("接続エラー")
    return "成功！"

try:
    result = unstable_operation()
    print(result)
except ConnectionError:
    print("操作に失敗しました")
```

## 📝 練習問題

### 問題1: 電卓プログラム
ユーザーから2つの数値と演算子を入力し、計算を行うプログラムを作成してください。
すべての可能なエラーを適切に処理してください。

### 問題2: ファイル読み込みツール
ファイル名のリストを受け取り、各ファイルを読み込んで内容を表示するプログラムを作成してください。
エラーが発生しても処理を続行し、最後に成功・失敗の統計を表示してください。

### 問題3: カスタム例外システム
銀行口座システムを作成し、以下のカスタム例外を実装してください：
- `InsufficientFundsError`: 残高不足
- `InvalidAmountError`: 無効な金額
- `AccountLockedError`: 口座がロックされている

### 問題4: データパーサー
JSON、CSV、テキストファイルを読み込むパーサーを作成してください。
ファイル形式の自動判定とエラーハンドリングを実装してください。

## 🎯 このセクションで学んだこと

- ✅ try-except文による例外処理
- ✅ 複数の例外の処理
- ✅ else節とfinally節の使い方
- ✅ raiseによる例外の発生
- ✅ カスタム例外の作成
- ✅ よく使う例外の種類
- ✅ 実践的なエラーハンドリング

## 🎉 中級編の完了

おめでとうございます！中級編をすべて学習しました。

次は **[03_実践編](../../03_実践編/)** に進んで、学んだ知識を活用した実践的なプロジェクトに挑戦しましょう！
