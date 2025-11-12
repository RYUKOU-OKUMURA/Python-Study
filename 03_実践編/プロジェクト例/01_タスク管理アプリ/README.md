# 📝 タスク管理アプリ (ToDoリスト)

コマンドラインで動作するシンプルなタスク管理アプリケーションです。

## 🎯 プロジェクトの目標

- タスクの追加、表示、完了、削除ができる
- JSONファイルでデータを永続化する
- ユーザーフレンドリーなインターフェースを提供する

## 📋 機能一覧

1. **タスクの追加**: 新しいタスクを追加
2. **タスク一覧**: すべてのタスクを表示
3. **タスクの完了**: タスクを完了状態にする
4. **タスクの削除**: タスクを削除する
5. **データの保存**: JSONファイルで永続化

## 🗂️ データ構造

```python
{
    "tasks": [
        {
            "id": 1,
            "title": "Pythonの勉強",
            "completed": false,
            "created_at": "2025-01-15 10:30:00"
        },
        {
            "id": 2,
            "title": "買い物に行く",
            "completed": true,
            "created_at": "2025-01-15 11:00:00"
        }
    ]
}
```

## 💻 実装例

### main.py

```python
import json
from datetime import datetime
from pathlib import Path

class TodoApp:
    """タスク管理アプリケーション"""

    def __init__(self, data_file='tasks.json'):
        self.data_file = Path(data_file)
        self.tasks = self.load_tasks()

    def load_tasks(self):
        """タスクを読み込む"""
        if self.data_file.exists():
            with open(self.data_file, 'r', encoding='utf-8') as file:
                data = json.load(file)
                return data.get('tasks', [])
        return []

    def save_tasks(self):
        """タスクを保存"""
        with open(self.data_file, 'w', encoding='utf-8') as file:
            json.dump({'tasks': self.tasks}, file, ensure_ascii=False, indent=2)

    def add_task(self, title):
        """タスクを追加"""
        task_id = max([task['id'] for task in self.tasks], default=0) + 1
        task = {
            'id': task_id,
            'title': title,
            'completed': False,
            'created_at': datetime.now().strftime('%Y-%m-%d %H:%M:%S')
        }
        self.tasks.append(task)
        self.save_tasks()
        print(f"✓ タスクを追加しました: {title}")

    def list_tasks(self):
        """タスク一覧を表示"""
        if not self.tasks:
            print("タスクがありません")
            return

        print("\n=== タスク一覧 ===")
        for task in self.tasks:
            status = "✓" if task['completed'] else " "
            print(f"[{status}] {task['id']}. {task['title']}")
        print()

    def complete_task(self, task_id):
        """タスクを完了"""
        for task in self.tasks:
            if task['id'] == task_id:
                task['completed'] = True
                self.save_tasks()
                print(f"✓ タスクを完了しました: {task['title']}")
                return
        print(f"ID {task_id} のタスクが見つかりません")

    def delete_task(self, task_id):
        """タスクを削除"""
        for i, task in enumerate(self.tasks):
            if task['id'] == task_id:
                title = task['title']
                self.tasks.pop(i)
                self.save_tasks()
                print(f"✓ タスクを削除しました: {title}")
                return
        print(f"ID {task_id} のタスクが見つかりません")

def main():
    """メイン関数"""
    app = TodoApp()

    while True:
        print("\n=== ToDoアプリ ===")
        print("1. タスク一覧")
        print("2. タスク追加")
        print("3. タスク完了")
        print("4. タスク削除")
        print("5. 終了")

        choice = input("\n選択してください (1-5): ")

        if choice == '1':
            app.list_tasks()
        elif choice == '2':
            title = input("タスク名: ")
            if title:
                app.add_task(title)
        elif choice == '3':
            app.list_tasks()
            try:
                task_id = int(input("完了するタスクのID: "))
                app.complete_task(task_id)
            except ValueError:
                print("無効なIDです")
        elif choice == '4':
            app.list_tasks()
            try:
                task_id = int(input("削除するタスクのID: "))
                app.delete_task(task_id)
            except ValueError:
                print("無効なIDです")
        elif choice == '5':
            print("終了します")
            break
        else:
            print("無効な選択です")

if __name__ == '__main__':
    main()
```

## 🚀 使い方

1. `main.py` を作成してコードを保存
2. ターミナルで実行: `python main.py`
3. メニューから操作を選択

## 🎯 改善アイデア

プログラムを拡張してみましょう：

1. **優先度の追加**: 高・中・低の優先度を設定
2. **期限の設定**: タスクに期限を設定して警告を表示
3. **カテゴリ分類**: タスクをカテゴリ別に整理
4. **検索機能**: キーワードでタスクを検索
5. **統計機能**: 完了したタスクの数を表示
6. **色付き表示**: 完了・未完了で色を変える（coloramaライブラリ）

## 📝 練習課題

1. 期限機能を追加してください
2. タスクの編集機能を追加してください
3. カテゴリ機能を追加してください
4. 完了したタスクを別ファイルに移動する機能を追加してください

## 🎓 学習ポイント

このプロジェクトで学べること：
- クラスの設計と実装
- JSONファイルの読み書き
- リストと辞書の操作
- ユーザー入力の処理
- 例外処理
- datetimeモジュールの使用
