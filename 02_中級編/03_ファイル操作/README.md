# 03. ファイル操作

ファイルの読み書きは、プログラミングの基本的なスキルです。テキストファイル、CSV、JSONなど、様々な形式のファイルを扱う方法を学びます。

## 📄 テキストファイルの操作

### ファイルの読み込み

```python
# 方法1: with文を使った安全な読み込み（推奨）
with open('sample.txt', 'r', encoding='utf-8') as file:
    content = file.read()
    print(content)
# withブロックを抜けると自動的にファイルが閉じられる

# 方法2: 1行ずつ読み込み
with open('sample.txt', 'r', encoding='utf-8') as file:
    for line in file:
        print(line.strip())  # 改行を除去

# 方法3: すべての行をリストとして読み込み
with open('sample.txt', 'r', encoding='utf-8') as file:
    lines = file.readlines()
    print(lines)
```

### ファイルの書き込み

```python
# 新規作成または上書き（'w'モード）
with open('output.txt', 'w', encoding='utf-8') as file:
    file.write("こんにちは\n")
    file.write("Pythonの世界へ\n")

# 追記（'a'モード）
with open('output.txt', 'a', encoding='utf-8') as file:
    file.write("追加の行\n")

# 複数行を一度に書き込み
lines = ["1行目\n", "2行目\n", "3行目\n"]
with open('output.txt', 'w', encoding='utf-8') as file:
    file.writelines(lines)
```

### ファイルモード

| モード | 説明 |
|-------|------|
| 'r' | 読み込み（デフォルト） |
| 'w' | 書き込み（既存ファイルは上書き） |
| 'a' | 追記（ファイル末尾に追加） |
| 'x' | 新規作成（ファイルが存在するとエラー） |
| 'r+' | 読み書き |
| 'b' | バイナリモード（'rb', 'wb'など） |

### ファイルの存在確認

```python
import os
from pathlib import Path

# 方法1: os.path
if os.path.exists('sample.txt'):
    print("ファイルが存在します")

# 方法2: pathlib（推奨）
path = Path('sample.txt')
if path.exists():
    print("ファイルが存在します")

if path.is_file():
    print("ファイルです")

if path.is_dir():
    print("ディレクトリです")
```

## 📊 CSVファイルの操作

CSVファイルは、データを扱う際によく使われる形式です。

### CSVの読み込み

```python
import csv

# 基本的な読み込み
with open('data.csv', 'r', encoding='utf-8') as file:
    csv_reader = csv.reader(file)
    for row in csv_reader:
        print(row)  # 各行はリストとして読み込まれる

# ヘッダー行を飛ばす
with open('data.csv', 'r', encoding='utf-8') as file:
    csv_reader = csv.reader(file)
    next(csv_reader)  # ヘッダー行をスキップ
    for row in csv_reader:
        print(row)

# 辞書として読み込み（DictReader）
with open('data.csv', 'r', encoding='utf-8') as file:
    csv_reader = csv.DictReader(file)
    for row in csv_reader:
        print(row['name'], row['age'])  # カラム名でアクセス
```

### CSVの書き込み

```python
import csv

# 基本的な書き込み
data = [
    ['名前', '年齢', '都市'],
    ['太郎', 25, '東京'],
    ['花子', 30, '大阪'],
    ['次郎', 28, '名古屋']
]

with open('output.csv', 'w', encoding='utf-8', newline='') as file:
    csv_writer = csv.writer(file)
    csv_writer.writerows(data)

# 辞書として書き込み（DictWriter）
data = [
    {'name': '太郎', 'age': 25, 'city': '東京'},
    {'name': '花子', 'age': 30, 'city': '大阪'}
]

with open('output.csv', 'w', encoding='utf-8', newline='') as file:
    fieldnames = ['name', 'age', 'city']
    csv_writer = csv.DictWriter(file, fieldnames=fieldnames)

    csv_writer.writeheader()  # ヘッダー行を書き込み
    csv_writer.writerows(data)
```

## 🗂️ JSONファイルの操作

JSONは、データを構造化して保存する際に広く使われる形式です。

### JSONの読み込み

```python
import json

# ファイルからJSONを読み込み
with open('data.json', 'r', encoding='utf-8') as file:
    data = json.load(file)
    print(data)

# JSON文字列を辞書に変換
json_string = '{"name": "太郎", "age": 25}'
data = json.loads(json_string)
print(data['name'])
```

### JSONの書き込み

```python
import json

# 辞書をJSONファイルに保存
data = {
    "name": "太郎",
    "age": 25,
    "hobbies": ["読書", "音楽", "プログラミング"],
    "address": {
        "city": "東京",
        "zip": "100-0001"
    }
}

# インデント付きで保存（読みやすい）
with open('output.json', 'w', encoding='utf-8') as file:
    json.dump(data, file, ensure_ascii=False, indent=2)

# 辞書をJSON文字列に変換
json_string = json.dumps(data, ensure_ascii=False, indent=2)
print(json_string)
```

### JSON設定ファイルの例

```python
# config.json
{
  "app_name": "My Application",
  "version": "1.0.0",
  "database": {
    "host": "localhost",
    "port": 5432,
    "name": "myapp"
  },
  "features": {
    "debug": true,
    "logging": true
  }
}

# 読み込み
import json

with open('config.json', 'r') as file:
    config = json.load(file)

print(config['app_name'])
print(config['database']['host'])
```

## 📁 ディレクトリ操作

### ディレクトリの作成と削除

```python
import os
from pathlib import Path

# os.pathを使う方法
if not os.path.exists('new_folder'):
    os.mkdir('new_folder')  # ディレクトリを作成

os.makedirs('parent/child/grandchild', exist_ok=True)  # 階層的に作成

# pathlibを使う方法（推奨）
path = Path('new_folder')
path.mkdir(exist_ok=True)

path = Path('parent/child/grandchild')
path.mkdir(parents=True, exist_ok=True)
```

### ディレクトリ内のファイル一覧

```python
import os
from pathlib import Path

# os.listdirを使う方法
files = os.listdir('.')
print(files)

# pathlibを使う方法（推奨）
path = Path('.')

# すべてのファイルとディレクトリ
for item in path.iterdir():
    print(item)

# 特定のパターンにマッチするファイル
for file in path.glob('*.txt'):
    print(file)

# 再帰的に検索
for file in path.rglob('*.py'):
    print(file)
```

### パスの操作

```python
from pathlib import Path
import os

path = Path('/home/user/documents/report.pdf')

# パスの要素
print(path.name)        # report.pdf
print(path.stem)        # report
print(path.suffix)      # .pdf
print(path.parent)      # /home/user/documents
print(path.parts)       # ('/', 'home', 'user', 'documents', 'report.pdf')

# パスの結合
base = Path('/home/user')
full = base / 'documents' / 'report.pdf'

# 絶対パスと相対パス
print(path.absolute())
print(path.relative_to('/home/user'))

# ホームディレクトリ
home = Path.home()
print(home)

# 現在のディレクトリ
current = Path.cwd()
print(current)
```

## 📝 実践例題

### 例題1: ログファイルの分析

```python
from pathlib import Path
from collections import Counter

def analyze_log(log_file):
    """ログファイルを分析"""
    path = Path(log_file)

    if not path.exists():
        print("ファイルが見つかりません")
        return

    line_count = 0
    error_count = 0
    warning_count = 0
    errors = []

    with open(path, 'r', encoding='utf-8') as file:
        for line in file:
            line_count += 1
            if 'ERROR' in line:
                error_count += 1
                errors.append(line.strip())
            elif 'WARNING' in line:
                warning_count += 1

    print(f"総行数: {line_count}")
    print(f"エラー: {error_count}")
    print(f"警告: {warning_count}")

    if errors:
        print("\nエラーログ:")
        for error in errors[:5]:  # 最初の5件
            print(error)

# 使用例
analyze_log('app.log')
```

### 例題2: CSVデータの集計

```python
import csv
from collections import defaultdict

def summarize_sales(csv_file):
    """売上データを集計"""
    sales_by_product = defaultdict(int)
    total_sales = 0

    with open(csv_file, 'r', encoding='utf-8') as file:
        reader = csv.DictReader(file)
        for row in reader:
            product = row['product']
            amount = int(row['amount'])
            sales_by_product[product] += amount
            total_sales += amount

    print("商品別売上:")
    for product, amount in sorted(sales_by_product.items(),
                                   key=lambda x: x[1],
                                   reverse=True):
        print(f"{product}: {amount:,}円")

    print(f"\n総売上: {total_sales:,}円")

# 使用例
# sales.csv の内容:
# product,amount
# りんご,150
# バナナ,120
# りんご,150
# オレンジ,180
# バナナ,120

summarize_sales('sales.csv')
```

### 例題3: 設定ファイルの管理

```python
import json
from pathlib import Path

class ConfigManager:
    """設定ファイルを管理するクラス"""

    def __init__(self, config_file='config.json'):
        self.config_file = Path(config_file)
        self.config = self.load()

    def load(self):
        """設定を読み込む"""
        if self.config_file.exists():
            with open(self.config_file, 'r', encoding='utf-8') as file:
                return json.load(file)
        return {}

    def save(self):
        """設定を保存"""
        with open(self.config_file, 'w', encoding='utf-8') as file:
            json.dump(self.config, file, ensure_ascii=False, indent=2)

    def get(self, key, default=None):
        """設定値を取得"""
        return self.config.get(key, default)

    def set(self, key, value):
        """設定値を変更"""
        self.config[key] = value
        self.save()

# 使用例
config = ConfigManager()
config.set('username', '太郎')
config.set('theme', 'dark')

print(config.get('username'))
print(config.get('theme'))
```

### 例題4: バックアップツール

```python
from pathlib import Path
import shutil
from datetime import datetime

def backup_files(source_dir, backup_dir):
    """ファイルをバックアップ"""
    source = Path(source_dir)
    backup = Path(backup_dir)

    # バックアップディレクトリを作成
    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    backup_path = backup / f"backup_{timestamp}"
    backup_path.mkdir(parents=True, exist_ok=True)

    # ファイルをコピー
    count = 0
    for file in source.rglob('*'):
        if file.is_file():
            relative = file.relative_to(source)
            dest = backup_path / relative
            dest.parent.mkdir(parents=True, exist_ok=True)
            shutil.copy2(file, dest)
            count += 1

    print(f"{count}個のファイルをバックアップしました")
    print(f"バックアップ先: {backup_path}")

# 使用例
backup_files('documents', 'backups')
```

## 📝 練習問題

### 問題1: テキストファイルの統計
テキストファイルを読み込み、以下の情報を表示するプログラムを作成してください：
- 総行数
- 総単語数
- 総文字数

### 問題2: CSVの変換
CSVファイルを読み込み、特定のカラムでソートして新しいCSVファイルに書き出すプログラムを作成してください。

### 問題3: JSONデータベース
JSONファイルを使った簡単なデータベースを作成してください：
- データの追加
- データの検索
- データの更新
- データの削除

### 問題4: ログローテーション
指定したサイズを超えたログファイルを自動的にバックアップし、新しいログファイルを作成するプログラムを作成してください。

## 🎯 このセクションで学んだこと

- ✅ テキストファイルの読み書き
- ✅ CSVファイルの操作
- ✅ JSONファイルの扱い
- ✅ ディレクトリの操作
- ✅ パスの操作
- ✅ ファイルの存在確認

## ➡️ 次のステップ

ファイル操作を理解したら、次は **[04_例外処理](../04_例外処理/)** に進みましょう！
