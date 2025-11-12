# 02. モジュールとパッケージ

コードを整理し、再利用しやすくするために、モジュールとパッケージの使い方を学びます。

## 📦 モジュールとは

モジュールは、Pythonコードが書かれた.pyファイルです。関数やクラスをまとめて、他のプログラムから利用できます。

## 🔧 モジュールの作成とインポート

### モジュールの作成

```python
# math_utils.py というファイルを作成
def add(a, b):
    """加算"""
    return a + b

def subtract(a, b):
    """減算"""
    return a - b

def multiply(a, b):
    """乗算"""
    return a * b

PI = 3.14159
```

### モジュールのインポート

```python
# 方法1: モジュール全体をインポート
import math_utils

result = math_utils.add(5, 3)
print(result)  # 8
print(math_utils.PI)  # 3.14159

# 方法2: 特定の関数だけをインポート
from math_utils import add, subtract

result = add(10, 5)  # math_utils. が不要
print(result)  # 15

# 方法3: すべてをインポート（非推奨）
from math_utils import *

# 方法4: 別名をつける
import math_utils as mu

result = mu.multiply(4, 5)
print(result)  # 20

# 方法5: 関数に別名をつける
from math_utils import add as plus

result = plus(3, 7)
print(result)  # 10
```

## 📚 標準ライブラリ

Pythonには便利な標準ライブラリが豊富に用意されています。

### よく使う標準ライブラリ

```python
# math - 数学関数
import math

print(math.sqrt(16))      # 4.0（平方根）
print(math.pi)            # 3.141592...
print(math.ceil(4.3))     # 5（切り上げ）
print(math.floor(4.7))    # 4（切り捨て）

# random - 乱数生成
import random

print(random.randint(1, 10))        # 1から10のランダムな整数
print(random.random())              # 0.0から1.0のランダムな実数
print(random.choice([1, 2, 3, 4]))  # リストからランダムに選択

# datetime - 日付と時刻
from datetime import datetime, date, timedelta

now = datetime.now()
print(f"現在時刻: {now}")
print(f"今日の日付: {date.today()}")

# 日付の計算
tomorrow = date.today() + timedelta(days=1)
print(f"明日: {tomorrow}")

# os - オペレーティングシステム
import os

print(f"現在のディレクトリ: {os.getcwd()}")
print(f"ファイル一覧: {os.listdir('.')}")

# sys - システム関連
import sys

print(f"Pythonのバージョン: {sys.version}")
print(f"コマンドライン引数: {sys.argv}")
```

### 文字列処理

```python
# re - 正規表現
import re

text = "私のメールはtest@example.comです"
pattern = r'[\w\.-]+@[\w\.-]+\.\w+'
email = re.search(pattern, text)
print(email.group())  # test@example.com

# string - 文字列定数
import string

print(string.ascii_lowercase)  # abcdefghijklmnopqrstuvwxyz
print(string.digits)           # 0123456789
```

### コレクション

```python
# collections - 特殊なコンテナ
from collections import Counter, defaultdict, namedtuple

# Counter - 要素の出現回数をカウント
words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
counter = Counter(words)
print(counter)  # Counter({'apple': 3, 'banana': 2, 'orange': 1})
print(counter.most_common(2))  # 最も多い2つ

# defaultdict - デフォルト値を持つ辞書
dd = defaultdict(int)
dd['count'] += 1  # キーがなくても0から始まる
print(dd['count'])  # 1

# namedtuple - 名前付きタプル
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(p.x, p.y)  # 10 20
```

### ファイルとパス

```python
# pathlib - パス操作（モダンな方法）
from pathlib import Path

# パスの作成
path = Path('folder') / 'subfolder' / 'file.txt'
print(path)

# パスの情報
print(path.name)       # ファイル名
print(path.suffix)     # 拡張子
print(path.parent)     # 親ディレクトリ

# ファイルの存在確認
if path.exists():
    print("ファイルが存在します")

# ディレクトリ内のファイル一覧
for file in Path('.').glob('*.py'):
    print(file)
```

## 📦 パッケージ

パッケージは、複数のモジュールをまとめたものです。

### パッケージの構造

```
my_package/
    __init__.py          # パッケージの初期化ファイル
    module1.py
    module2.py
    sub_package/
        __init__.py
        module3.py
```

### __init__.pyの役割

```python
# my_package/__init__.py
"""
このファイルがあるディレクトリはパッケージとして認識される
"""

# パッケージレベルでインポートする関数を定義
from .module1 import function1
from .module2 import function2

__all__ = ['function1', 'function2']
```

### パッケージの使用

```python
# パッケージ全体をインポート
import my_package

# モジュールを指定してインポート
from my_package import module1
from my_package.sub_package import module3

# 特定の関数をインポート
from my_package.module1 import function1
```

## 🌐 サードパーティライブラリ

### pipによるインストール

```bash
# ライブラリのインストール
pip install requests

# 特定のバージョンをインストール
pip install requests==2.28.0

# インストール済みのライブラリ一覧
pip list

# ライブラリのアンインストール
pip uninstall requests

# requirements.txtからインストール
pip install -r requirements.txt
```

### requirements.txtの作成

```bash
# 現在の環境のライブラリをエクスポート
pip freeze > requirements.txt
```

```
# requirements.txt の例
requests==2.28.0
numpy==1.24.0
pandas==1.5.0
```

### よく使うライブラリ

```python
# requests - HTTP通信
import requests

response = requests.get('https://api.github.com')
print(response.status_code)  # 200
print(response.json())        # JSONデータを取得

# json - JSON処理
import json

# 辞書をJSONに変換
data = {"name": "太郎", "age": 25}
json_str = json.dumps(data, ensure_ascii=False)
print(json_str)

# JSONを辞書に変換
data = json.loads(json_str)
print(data["name"])
```

## 📝 実践例題

### 例題1: ユーティリティモジュール

```python
# string_utils.py
"""文字列処理のユーティリティモジュール"""

def reverse_string(text):
    """文字列を反転"""
    return text[::-1]

def count_words(text):
    """単語数をカウント"""
    return len(text.split())

def is_palindrome(text):
    """回文判定"""
    cleaned = text.replace(" ", "").lower()
    return cleaned == cleaned[::-1]

def title_case(text):
    """各単語の先頭を大文字に"""
    return text.title()

# 使用例
if __name__ == "__main__":
    print(reverse_string("Hello"))
    print(count_words("Python is great"))
    print(is_palindrome("level"))
```

### 例題2: 設定ファイルの管理

```python
# config.py
"""アプリケーション設定"""

class Config:
    """設定クラス"""
    APP_NAME = "My Application"
    VERSION = "1.0.0"
    DEBUG = True

    # データベース設定
    DB_HOST = "localhost"
    DB_PORT = 5432
    DB_NAME = "myapp"

    # API設定
    API_TIMEOUT = 30
    MAX_RETRIES = 3

# main.py
from config import Config

print(f"{Config.APP_NAME} v{Config.VERSION}")
if Config.DEBUG:
    print("デバッグモード")
```

### 例題3: ログ記録

```python
# logger_utils.py
"""ログ記録のユーティリティ"""

import logging
from datetime import datetime

def setup_logger(name, log_file='app.log', level=logging.INFO):
    """ロガーをセットアップ"""
    formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
    )

    handler = logging.FileHandler(log_file)
    handler.setFormatter(formatter)

    logger = logging.getLogger(name)
    logger.setLevel(level)
    logger.addHandler(handler)

    return logger

# 使用例
if __name__ == "__main__":
    logger = setup_logger('my_app')
    logger.info('アプリケーション起動')
    logger.warning('警告メッセージ')
    logger.error('エラーメッセージ')
```

## 📝 練習問題

### 問題1: 計算機モジュール
以下の関数を含む`calculator.py`モジュールを作成してください：
- 四則演算
- べき乗
- 平方根
- 階乗

### 問題2: データ処理パッケージ
以下の構造のパッケージを作成してください：
```
data_processor/
    __init__.py
    cleaner.py      # データクリーニング関数
    validator.py    # データ検証関数
    formatter.py    # データフォーマット関数
```

### 問題3: ユーザー管理システム
標準ライブラリを使って、ユーザー情報を管理するモジュールを作成してください：
- ユーザーの追加・削除・検索
- データの永続化（JSONファイルに保存）
- 日付の記録（作成日・更新日）

## 🎯 このセクションで学んだこと

- ✅ モジュールの作成とインポート
- ✅ 標準ライブラリの活用
- ✅ パッケージの構造と使い方
- ✅ pipによるライブラリ管理
- ✅ requirements.txtの使い方
- ✅ よく使うライブラリの紹介

## ➡️ 次のステップ

モジュールとパッケージを理解したら、次は **[03_ファイル操作](../03_ファイル操作/)** に進みましょう！
