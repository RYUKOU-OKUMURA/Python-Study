# 01. オブジェクト指向プログラミング

オブジェクト指向プログラミング（OOP）は、現代のプログラミングで最も重要な概念の一つです。データと処理を一つにまとめることで、より整理された保守しやすいコードが書けるようになります。

## 🎯 オブジェクト指向とは

オブジェクト指向の主要な概念：

1. **クラス**: オブジェクトの設計図
2. **オブジェクト**: クラスから作られる実体
3. **カプセル化**: データと処理をまとめる
4. **継承**: 既存のクラスを拡張する
5. **ポリモーフィズム**: 同じインターフェースで異なる動作

## 📦 クラスとオブジェクト

### クラスの基本

```python
# シンプルなクラスの定義
class Dog:
    """犬を表すクラス"""

    def bark(self):
        """吠える"""
        print("ワンワン！")

# オブジェクトの作成（インスタンス化）
my_dog = Dog()
my_dog.bark()  # "ワンワン！"
```

### コンストラクタ（__init__）

```python
class Dog:
    """犬を表すクラス"""

    def __init__(self, name, age):
        """コンストラクタ - オブジェクト作成時に呼ばれる"""
        self.name = name  # インスタンス変数
        self.age = age

    def bark(self):
        """吠える"""
        print(f"{self.name}がワンワン！")

    def get_info(self):
        """情報を返す"""
        return f"{self.name}は{self.age}歳です"

# オブジェクトの作成
dog1 = Dog("ポチ", 3)
dog2 = Dog("タロ", 5)

dog1.bark()  # "ポチがワンワン！"
print(dog1.get_info())  # "ポチは3歳です"
print(dog2.get_info())  # "タロは5歳です"
```

### インスタンス変数とクラス変数

```python
class Dog:
    """犬を表すクラス"""

    # クラス変数（全インスタンスで共有）
    species = "Canis familiaris"
    count = 0

    def __init__(self, name, age):
        # インスタンス変数（各インスタンス固有）
        self.name = name
        self.age = age
        Dog.count += 1  # クラス変数を更新

    def get_info(self):
        return f"{self.name}（{self.age}歳）- 種: {self.species}"

# 使用例
dog1 = Dog("ポチ", 3)
dog2 = Dog("タロ", 5)

print(dog1.get_info())
print(f"犬の総数: {Dog.count}")  # "犬の総数: 2"
```

### メソッドの種類

```python
class MyClass:
    class_var = "クラス変数"

    def __init__(self, value):
        self.instance_var = value

    # インスタンスメソッド
    def instance_method(self):
        """通常のメソッド - self を通してインスタンスにアクセス"""
        return f"インスタンス変数: {self.instance_var}"

    # クラスメソッド
    @classmethod
    def class_method(cls):
        """クラスメソッド - cls を通してクラスにアクセス"""
        return f"クラス変数: {cls.class_var}"

    # スタティックメソッド
    @staticmethod
    def static_method():
        """スタティックメソッド - クラスやインスタンスにアクセスしない"""
        return "スタティックメソッド"

# 使用例
obj = MyClass("テスト")
print(obj.instance_method())
print(MyClass.class_method())
print(MyClass.static_method())
```

## 🔐 カプセル化

### プライベート変数とメソッド

```python
class BankAccount:
    """銀行口座を表すクラス"""

    def __init__(self, owner, balance=0):
        self.owner = owner
        self.__balance = balance  # プライベート変数（名前マングリング）

    def deposit(self, amount):
        """入金"""
        if amount > 0:
            self.__balance += amount
            print(f"{amount}円を入金しました")
        else:
            print("入金額は正の数でなければなりません")

    def withdraw(self, amount):
        """出金"""
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            print(f"{amount}円を出金しました")
        else:
            print("残高不足または無効な金額です")

    def get_balance(self):
        """残高を取得"""
        return self.__balance

    def __str__(self):
        """文字列表現"""
        return f"{self.owner}の口座: {self.__balance}円"

# 使用例
account = BankAccount("太郎", 1000)
account.deposit(500)
account.withdraw(300)
print(account.get_balance())  # 1200
print(account)  # "太郎の口座: 1200円"

# account.__balance  # エラー！直接アクセスできない
```

### プロパティ（@property）

```python
class Temperature:
    """温度を管理するクラス"""

    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        """摂氏温度を取得"""
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        """摂氏温度を設定"""
        if value < -273.15:
            raise ValueError("絶対零度以下には設定できません")
        self._celsius = value

    @property
    def fahrenheit(self):
        """華氏温度を取得"""
        return (self._celsius * 9/5) + 32

    @fahrenheit.setter
    def fahrenheit(self, value):
        """華氏温度を設定"""
        self.celsius = (value - 32) * 5/9

# 使用例
temp = Temperature(25)
print(f"{temp.celsius}°C")       # 25°C
print(f"{temp.fahrenheit}°F")    # 77.0°F

temp.celsius = 30
print(f"{temp.fahrenheit}°F")    # 86.0°F
```

## 🧬 継承

### 基本的な継承

```python
# 親クラス（基底クラス）
class Animal:
    """動物を表す基底クラス"""

    def __init__(self, name):
        self.name = name

    def speak(self):
        """鳴く"""
        pass  # サブクラスで実装

    def info(self):
        """情報を表示"""
        return f"私は{self.name}です"

# 子クラス（派生クラス）
class Dog(Animal):
    """犬クラス - Animalを継承"""

    def speak(self):
        return "ワンワン！"

class Cat(Animal):
    """猫クラス - Animalを継承"""

    def speak(self):
        return "ニャー！"

# 使用例
dog = Dog("ポチ")
cat = Cat("タマ")

print(dog.info())   # "私はポチです"
print(dog.speak())  # "ワンワン！"
print(cat.speak())  # "ニャー！"
```

### super()の使用

```python
class Animal:
    """動物を表す基底クラス"""

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def info(self):
        return f"{self.name}（{self.age}歳）"

class Dog(Animal):
    """犬クラス"""

    def __init__(self, name, age, breed):
        super().__init__(name, age)  # 親クラスのコンストラクタを呼び出す
        self.breed = breed

    def info(self):
        # 親クラスのメソッドを呼び出して拡張
        base_info = super().info()
        return f"{base_info} - 犬種: {self.breed}"

# 使用例
dog = Dog("ポチ", 3, "柴犬")
print(dog.info())  # "ポチ（3歳） - 犬種: 柴犬"
```

### 多重継承

```python
class Flyable:
    """飛行能力を持つミックスインクラス"""

    def fly(self):
        return f"{self.name}が飛んでいます"

class Swimmable:
    """水泳能力を持つミックスインクラス"""

    def swim(self):
        return f"{self.name}が泳いでいます"

class Duck(Animal, Flyable, Swimmable):
    """アヒルクラス - 複数のクラスを継承"""

    def speak(self):
        return "ガーガー！"

# 使用例
duck = Duck("ドナルド", 2)
print(duck.speak())  # "ガーガー！"
print(duck.fly())    # "ドナルドが飛んでいます"
print(duck.swim())   # "ドナルドが泳いでいます"
```

## 🎭 ポリモーフィズム

```python
class Shape:
    """図形の基底クラス"""

    def area(self):
        """面積を計算（サブクラスで実装）"""
        raise NotImplementedError("サブクラスで実装してください")

class Rectangle(Shape):
    """長方形クラス"""

    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

class Circle(Shape):
    """円クラス"""

    def __init__(self, radius):
        self.radius = radius

    def area(self):
        import math
        return math.pi * self.radius ** 2

# ポリモーフィズムの例
shapes = [
    Rectangle(10, 5),
    Circle(7),
    Rectangle(3, 8)
]

# 同じインターフェース（area()）で異なるクラスを扱える
for shape in shapes:
    print(f"面積: {shape.area():.2f}")
```

## 🔧 特殊メソッド（マジックメソッド）

```python
class Book:
    """本を表すクラス"""

    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages

    def __str__(self):
        """print()で呼ばれる"""
        return f"『{self.title}』 - {self.author}"

    def __repr__(self):
        """開発者向けの文字列表現"""
        return f"Book('{self.title}', '{self.author}', {self.pages})"

    def __len__(self):
        """len()で呼ばれる"""
        return self.pages

    def __eq__(self, other):
        """==で呼ばれる"""
        return self.title == other.title and self.author == other.author

    def __lt__(self, other):
        """<で呼ばれる（ソートに使用）"""
        return self.pages < other.pages

# 使用例
book1 = Book("Python入門", "山田太郎", 300)
book2 = Book("Python実践", "山田太郎", 450)

print(book1)           # "『Python入門』 - 山田太郎"
print(len(book1))      # 300
print(book1 == book2)  # False
print(book1 < book2)   # True

books = [book2, book1]
books.sort()           # ページ数でソート
```

## 📝 実践例題

### 例題1: RPGキャラクターシステム

```python
class Character:
    """RPGキャラクターの基底クラス"""

    def __init__(self, name, hp, attack):
        self.name = name
        self.hp = hp
        self.max_hp = hp
        self.attack = attack

    def take_damage(self, damage):
        """ダメージを受ける"""
        self.hp = max(0, self.hp - damage)
        print(f"{self.name}は{damage}のダメージを受けた！（残りHP: {self.hp}）")

    def is_alive(self):
        """生きているか"""
        return self.hp > 0

    def __str__(self):
        return f"{self.name} (HP: {self.hp}/{self.max_hp}, 攻撃力: {self.attack})"

class Warrior(Character):
    """戦士クラス"""

    def __init__(self, name):
        super().__init__(name, hp=120, attack=15)

    def special_attack(self, target):
        """必殺技"""
        damage = self.attack * 2
        print(f"{self.name}の必殺技！")
        target.take_damage(damage)

class Mage(Character):
    """魔法使いクラス"""

    def __init__(self, name):
        super().__init__(name, hp=80, attack=10)
        self.mp = 50

    def cast_spell(self, target):
        """魔法を唱える"""
        if self.mp >= 10:
            damage = self.attack * 3
            self.mp -= 10
            print(f"{self.name}が魔法を唱えた！")
            target.take_damage(damage)
        else:
            print(f"{self.name}のMPが足りない！")

# 使用例
warrior = Warrior("勇者")
mage = Mage("魔法使い")

print(warrior)
print(mage)

warrior.special_attack(mage)
mage.cast_spell(warrior)
```

### 例題2: ショッピングカート

```python
class Product:
    """商品クラス"""

    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        return f"{self.name}: {self.price}円"

class ShoppingCart:
    """ショッピングカートクラス"""

    def __init__(self):
        self.items = []

    def add_item(self, product, quantity=1):
        """商品を追加"""
        self.items.append({"product": product, "quantity": quantity})
        print(f"{product.name} x {quantity} をカートに追加しました")

    def remove_item(self, product_name):
        """商品を削除"""
        self.items = [item for item in self.items
                      if item["product"].name != product_name]
        print(f"{product_name} をカートから削除しました")

    def get_total(self):
        """合計金額を計算"""
        return sum(item["product"].price * item["quantity"]
                   for item in self.items)

    def show_cart(self):
        """カートの内容を表示"""
        print("\n=== ショッピングカート ===")
        for item in self.items:
            product = item["product"]
            quantity = item["quantity"]
            subtotal = product.price * quantity
            print(f"{product.name} x {quantity} = {subtotal}円")
        print(f"合計: {self.get_total()}円")
        print("=" * 25)

# 使用例
cart = ShoppingCart()

apple = Product("りんご", 150)
banana = Product("バナナ", 120)
orange = Product("オレンジ", 180)

cart.add_item(apple, 3)
cart.add_item(banana, 2)
cart.add_item(orange, 1)
cart.show_cart()
```

## 📝 練習問題

### 問題1: 図書館システム
以下の仕様で図書館システムを作成してください：
- `Book`クラス: タイトル、著者、ISBN
- `Library`クラス: 本のリストを管理
- メソッド: 本の追加、検索、貸出、返却

### 問題2: 銀行システム
以下のクラスを実装してください：
- `Account`クラス: 普通預金口座
- `SavingsAccount`クラス: 利息がつく定期預金口座（Accountを継承）
- `CheckingAccount`クラス: 手数料がかかる当座預金口座（Accountを継承）

### 問題3: 幾何学図形
複数の図形クラスを作成し、面積と周囲の長さを計算できるようにしてください。
- 長方形、正方形、円、三角形

## 🎯 このセクションで学んだこと

- ✅ クラスとオブジェクトの概念
- ✅ コンストラクタとメソッド
- ✅ インスタンス変数とクラス変数
- ✅ カプセル化とプライベート変数
- ✅ プロパティの使い方
- ✅ 継承とsuper()
- ✅ ポリモーフィズム
- ✅ 特殊メソッド

## ➡️ 次のステップ

オブジェクト指向を理解したら、次は **[02_モジュールとパッケージ](../02_モジュールとパッケージ/)** に進みましょう！
