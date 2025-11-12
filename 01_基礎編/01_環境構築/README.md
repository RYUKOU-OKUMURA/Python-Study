# 01. 環境構築

プログラミングを始めるには、まずPythonをインストールし、コードを書くための環境を整える必要があります。

## 📥 Pythonのインストール

### Windows の場合

1. [Python公式サイト](https://www.python.org/downloads/)にアクセス
2. 「Download Python」ボタンをクリック
3. ダウンロードしたインストーラーを実行
4. **重要**: 「Add Python to PATH」にチェックを入れる
5. 「Install Now」をクリック

### macOS の場合

1. [Python公式サイト](https://www.python.org/downloads/)にアクセス
2. macOS用のインストーラーをダウンロード
3. ダウンロードしたファイルを実行してインストール

または、Homebrewを使う方法：
```bash
brew install python3
```

### Linux の場合

ターミナルで以下のコマンドを実行：

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3 python3-pip

# Fedora
sudo dnf install python3 python3-pip
```

## ✅ インストールの確認

ターミナル（WindowsではコマンドプロンプトまたはPowerShell）を開いて、以下のコマンドを実行：

```bash
python --version
```

または

```bash
python3 --version
```

`Python 3.x.x` のようにバージョンが表示されればOKです。

## 🖥️ エディタの選択

コードを書くためのエディタを選びましょう。初心者におすすめ：

### 1. Visual Studio Code（推奨）
- **特徴**: 無料、軽量、拡張機能が豊富
- **ダウンロード**: [https://code.visualstudio.com/](https://code.visualstudio.com/)
- **インストール後の設定**:
  1. 左側のExtensionsアイコンをクリック
  2. 「Python」で検索
  3. Microsoft公式のPython拡張機能をインストール

### 2. PyCharm Community Edition
- **特徴**: Python専用IDE、機能が豊富
- **ダウンロード**: [https://www.jetbrains.com/pycharm/download/](https://www.jetbrains.com/pycharm/download/)

### 3. Jupyter Notebook
- **特徴**: ブラウザで動作、学習に最適
- **インストール**:
```bash
pip install jupyter
```
- **起動方法**:
```bash
jupyter notebook
```

## 🎉 最初のプログラム

### Hello, World! を書いてみよう

1. エディタを開く
2. 新しいファイルを作成し、`hello.py` という名前で保存
3. 以下のコードを入力：

```python
print("Hello, World!")
```

4. ファイルを保存
5. ターミナルで実行：

```bash
python hello.py
```

または

```bash
python3 hello.py
```

「Hello, World!」と表示されれば成功です！

## 📝 練習問題

### 問題1
自分の名前を表示するプログラムを書いてみましょう。

```python
print("私の名前は〇〇です")
```

### 問題2
複数行を表示してみましょう。

```python
print("こんにちは")
print("Pythonの世界へようこそ")
print("楽しく学んでいきましょう！")
```

## 🎯 このセクションで学んだこと

- ✅ Pythonのインストール方法
- ✅ エディタの選択と設定
- ✅ 最初のプログラムの実行
- ✅ `print()` 関数の使い方

## ➡️ 次のステップ

環境構築ができたら、次は **[02_基本文法](../02_基本文法/)** に進みましょう！
