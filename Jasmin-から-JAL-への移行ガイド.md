# Jasmin から JAL への移行ガイド

Jasmin から JVM バイトコード開発のための **JAL（Java Assembly Language）** に移行される方のために，両者の主な違いと JAL の利点をわかりやすくまとめました。

[This page is also available in English.](Migration-from-Jasmin)

---

## 1. 文法と構造

- **Jasmin** は，JVM バイトコードに近い伝統的なアセンブラの文法を採用しています。  
- **JAL** は，Java に似た構造化された読みやすい文法を提供し，バイトコード操作に特化しています。

### クラス宣言の例

**Jasmin:**

```
jasmin
.class public MyClass
.super java/lang/Object

.method public <init>()V
  aload_0
  invokespecial java/lang/Object/<init>()V
  return
.end method
```

**JAL:**

```
public class MyClass (
  major_version=55,
  minor_version=0,
  super_class=java/lang/Object
) {
  public <init>()V {
    aload_0
    invokespecial java/lang/Object-><init>()V
    return
  }
}
```

JAL ではクラス宣言内にバージョンやスーパークラスなどのクラスメタデータをまとめて記述でき，コードの見通しが良くなっています。

### クラスメタデータ（補足）

JAL では `major_version`，`minor_version`，`super_class`，`interfaces` などのメタデータはすべて省略可能です。  
省略した場合は以下のデフォルト値が適用されます。

- `major_version` は JAL コンパイラ実行環境の JVM バージョンが使われます。  
- `minor_version` は `0` になります。  
- `super_class` は `java/lang/Object` になります。  
- `interfaces` は空（なし）になります。

つまり，クラス名だけを指定しても有効なクラス宣言が書けるため，素早くコーディングを始められます。

例：

```
class SimpleClass {
// バージョンとスーパークラスのデフォルトが自動的に適用されます。
}
```

---

## 2. メンバー参照

- **Jasmin** ではメソッドやフィールド名にドット区切りを使います（例：`java/lang/Object.<init>`）。  
- **JAL** ではメソッドには `->`，フィールドには `/` と型記述を明示的に使います。

例：
```
// JAL でのフィールド参照例
getstatic java/lang/System/out:Ljava/io/PrintStream;

// JAL でのメソッド参照例
invokevirtual java/io/PrintStream->println(Ljava/lang/String;)V;
```

このように明示的に書くことであいまいさを排除し，JVM の内部命名規則に沿った記述が可能です。

---

## 3. ラベルと制御フロー

- **Jasmin** は単純なラベルとジャンプを使います。  
- **JAL** も似ていますが，より読みやすい構造化された例外処理や名前付きローカル変数をサポートしています。

```
LoopStart:
iload_1
bipush 10
if_icmpge LoopEnd
// ...
LoopEnd:
return
```

---

## 4. ローカル変数の名前付け

- **Jasmin** はローカル変数を数値インデックスだけで管理します。  
- **JAL** は任意で名前をつけられ，コードの可読性が向上します。

```
istore 0 [->counter]
iload counter
```

---

## 5. 例外処理

- **Jasmin** は例外テーブルを手動で管理しなければなりません。  
- **JAL** はラベルベースで読みやすい try-catch-finally 構文を提供します。

```
tryStart: [~tryEnd, java/lang/Exception: catchStart, ->finallyStart]
tryEnd:
catchStart:
// ハンドラコード
finallyStart:
// finally コード
```

---

## 6. StackMapFrame

- **Jasmin** では StackMapFrame を手動で管理する必要があります。  
- **JAL** は StackMapFrame を自動生成し，検証時のエラーや手間を大幅に減らしてくれます。

---

## 7. Jasmin と比べた JAL のメリット

| 特徴                      | Jasmin             | JAL                              |
|--------------------------|--------------------|---------------------------------|
| 文法スタイル             | 伝統的なアセンブラ | Java 風の構造化文法              |
| クラスメタデータの記述   | 別々のディレクティブ | クラス宣言内にまとめて記述      |
| メンバー参照の文法       | ドット表記         | 明示的な `->` と `/` 記法       |
| ローカル変数の名前付け   | 数値のみ           | 名前付け可能                    |
| 例外処理                 | 手動テーブル       | ラベルベースの try-catch-finally |
| StackMapFrame 管理       | 手動               | 自動                           |
| 可読性・保守性           | 中程度             | 高い                           |

---

## 8. まとめ

- JAL は文法がより洗練されており，複雑な JVM バイトコード開発に適しています。  
- 面倒な JVM の細かい仕様を自動化し，バグやミスを減らします。  
- JVM の内部命名規則を明示的に取り入れ，ツール連携やメンテナンス性を高めています。

Jasmin から JAL へ移行すれば，よりモダンで保守しやすい JVM アセンブリ言語の世界が広がることでしょう。

---

ハッピー，バイト・コーディング！
