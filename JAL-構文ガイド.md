# JAL 言語の構文ガイド

JAL（Java Assembly Language） へようこそ。  
JAL は JVM のバイトコード操作と開発に特化した強力で表現力豊かなアセンブリ言語です。  
本書は JAL の構文や使い方を詳細に解説し，安心してJALソースファイルを読み書きできるように設計されています。

[This page is available in English](JAL-Syntax-Guide)

---

## 概要

JAL は Java 仮想マシン（JVM）向けに特化したアセンブリ言語です。  
JVMのバイトコード命令を人間に読みやすく構造化された形式で提供し，さらに使いやすさを高めるための拡張を加えています。  

クラスやインターフェース，フィールド，メソッド，そしてメソッド内の命令をJVMバイトコードに密接に関連した構文で記述できるのが特徴です。

---

## 主要な概念

### クラスとインターフェースの宣言

JALのソースファイルは複数のクラスやインターフェースを定義できます。  
宣言構文は Java に似ていますが，バイトコードレベルの詳細に特化し，簡潔に書けるようになっています。

``
class MyClass (major_version=55, minor_version=0) {
// クラスの内容
}
```


- `class` または `interface` キーワードで開始します。
- バージョン番号で対象 JVM のバージョンを指定します。
- 継承や実装するインターフェースはメタデータとして設定できます。

### クラスのメタデータ

クラス宣言内で詳細なメタデータを埋め込めます。  
これらのメタデータは JVM ランタイムやクラスファイルの構造に関わる重要な属性を制御します。

- **`major_version`** と **`minor_version`**  
  クラスファイルのバージョンを指定し，そのクラスがロード可能な JVM の最低バージョンを決定します。  
  例：`major_version=55` は Java 11 を意味します。  
- **`super_class`**  
  継承するスーパークラスの完全修飾名を指定します。省略すると`java/lang/Object`がデフォルトです。  
  例：`super_class=java/lang/Number`  
- **`interfaces`**  
  実装するインターフェースを 1 つ以上カンマ区切りで指定します。  
  例：`interfaces=java/io/Serializable,java/lang/Cloneable`

これらはクラス名の後の丸括弧内でカンマ区切りで記述します。

### アクセス修飾子と属性

クラス，メソッド，フィールドに対して JVM のアクセスフラグを指定できます。  

例：  

```
public static final class MyClass { ... }
private volatile int myField;
protected synchronized void myMethod() { ... }
```

これらは JVM のアクセス制御や動作に直接対応します。

### フィールド

フィールドは修飾子，名前，型記述子，初期定数値（任意）を指定してクラス内に宣言します。

```
private static final myField: I = 123;
```

`I` は `int` の JVM 型記述子です。

### メソッドとメソッドシグネチャ

メソッドは修飾子，名前，メソッド記述子（引数と戻り値の型）で定義します。

```
public static main([Ljava/lang/String;)V {
// 命令列
}
```

- メソッド名は通常の識別子か，特別なJVMメソッド名（例：`<init>`や`<clinit>`）が使えます。
- メソッド記述子はJVM仕様に従います。例：`([Ljava/lang/String;)V`は引数がString配列で戻り値voidを表します。

---

## 命令とラベル

### 命令

メソッド本体では，JVMのバイトコード命令を1行ずつ記述します。  
JALはJVMの全命令セットをサポートし，引数にはリテラルやクラス・フィールド・メソッドの参照，ラベル，数値定数が使えます。

- フィールド・メソッド参照は以下の形式で明示的に記述します。  
- 命令例：

```
getstatic java/lang/System->out:Ljava/io/PrintStream;
ldc "Hello, World!"
invokevirtual java/io/PrintStream->println(Ljava/lang/String;)V
return
```

### ラベルと制御フロー

ジャンプや分岐，例外ハンドラの位置を示すラベルを宣言できます。

```
loopStart:
  iload_0
  ifeq loopEnd
  iinc 0 1
  goto loopStart
loopEnd:
```


ラベルはコロン（:）で終わり，ジャンプ命令のターゲットになります。

### Try-Catch-Finally ブロック

ラベルベースで例外処理領域を指定可能です。

```
tryStart: [~tryEnd, java/lang/Exception: catchStart, ->finallyStart]
tryEnd:
catchStart:
finallyStart:
```

- `tryStart`から`tryEnd`までの領域を`java/lang/Exception`でキャッチし，`catchStart`へ移動。  
- `finallyStart`はfinallyブロックの開始位置。  
- JVMの例外テーブルに相当する情報を可読性高く記述できます。

---

## 型記述子

JALはJVM標準の型記述子を使用します。

| 記述子          | 型         | 使用例                   |
|-----------------|------------|--------------------------|
| `B`             | byte       | `myField: B`             |
| `C`             | char       | `charVal: C`             |
| `D`             | double     | `doubleVal: D`           |
| `F`             | float      | `floatVal: F`            |
| `I`             | int        | `intVal: I`              |
| `J`             | long       | `longVal: J`             |
| `S`             | short      | `shortVal: S`            |
| `Z`             | boolean    | `boolVal: Z`             |
| `V`             | void       | メソッドの戻り値のみ使用 |
| `L<classname>;` | オブジェクト型 | `Ljava/lang/String;`      |

配列は`[`で始まります。例えば， `[I`は int の配列を指します。

---

## メソッド記述子

引数の型と戻り値の型を括弧で囲みます。  

例：  

```
([Ljava/lang/String;)V
()Ljava/lang/String;
([IIDLjava/lang/Object;[Ljava/lang/String;)[Ljava/lang/String;
```


これらは，それぞれ
+ 引数が String 配列で戻り値 void
+ 引数なしで戻り値が String
+ 複数引数（配列の integer, integer, double, Object, 配列の String）で戻り値 String 配列を意味します。

---

## メンバー参照

JALではフィールドやメソッドを命令内で参照するとき，曖昧さを排除し，JVMの仕様に忠実な表記が必要です。

### 一般的な形式

#### フィールド参照

```
owner_class/field_name:type_descriptor
```

- `owner_class`はJVM内部形式の完全修飾クラス名（`/`区切り）  
- `field_name`はフィールド名  
- `type_descriptor`はJVM型記述子

例：  

```
java/lang/System/out:Ljava/io/PrintStream;
```

#### メソッド参照

```
owner_class->method_name(method_descriptor)
```

例：  

```
java/io/PrintStream->println(Ljava/lang/String;)V
```


---

### オーナークラスの省略

現在のクラスのメンバーを参照する際は，`owner_class`部分を省略可能です。

- フィールド参照：`fieldName:type_descriptor`  
- メソッド参照：`methodName(method_descriptor)`

例：  

```
getfield myField:I;
invokevirtual ->helperMethod()V;
```

---

### 注意点

- 省略した場合は必ず現在編集中のクラスを指します。  
- 外部クラスのメンバーは，省略が出来ないために完全修飾名を必須とします。  

---

## ローカル変数と名前付きスロット

JALではローカル変数に名前を付けられ，可読性が向上します。

```
istore 0 [->example]
iload example
```


- スロット番号 0 に `example` という名前を付与しています。  
- 名前は任意ですが，使うと理解しやすくなります。

---

## 追加機能

### StackMapFrameの自動計算

JALコンパイラはJVM検証に必要なStackMapFrameを自動生成し，手動管理の手間を省きます。

### Try-Catch-Finally構文の直接指定

ラベルによる例外処理ブロックの記述で，例外処理が簡潔かつ明瞭になります。

---

## JALソースファイルの書き方まとめ

- クラスまたはインターフェースを宣言し，バージョンや継承情報を指定する。  
- フィールドやメソッドをアクセス修飾子付きで定義する。  
- メソッド本体を命令の列として書き，ラベルで制御フローを管理する。  
- JVM標準の型記述子を使って型を指定する。  
- メンバー参照はオーナークラスを明示するか，現在クラスの省略記法を使う。  
- 名前付きローカル変数を利用してコードを読みやすくする。  
- ラベルによる例外処理の範囲指定が可能。  
- StackMapFrame はコンパイラ任せで安心。

---

## 結びに

JAL は JVM バイトコード開発に，アセンブリレベルの細かさと使いやすさを融合させた言語です。  
ユーザーフレンドリーな構文や機能により， JVM 内部を直接扱う作業が格段に明確かつ保守的になります。  

JAL を使って，より深く JVM の世界を探求してみてください。  

