# JAL 命令リファレンス

このドキュメントは JAL (Java Assembler Language) の命令についてまとめたものです。

[This page is also available in English.](JAL-Instructions-Reference)

---

## 命令の概念

命令とは， JAL 言語というインタフェースを通じて JVM に現在のフレームで行ってほしい動作を指示するものです。
フレームとはそのメソッドごとのローカル変数と，スタック状態のことで各命令はこれらを操作します。

各命令におけるスタックに与える影響やローカル変数の変化は，[Java Virtual Machine Specification SE 24](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-6.html) で定義されているものと完全に同じ， JAL はあくまでも命令を人間が書くためのインタフェースです。

## 命令の基本構成

```
命令名 [オペランド1 [, オペランド2, ...]]
```

- `命令名` は JVM が定義する命令の名前です（例: `iload`, `istore`）。
- `オペランド` は命令に必要な引数で，次のようなものがあります：
  + 数値や文字列リテラル（例: `42`, `"Hello"`）
  + クラス名やメソッド名（例: `java/lang/String`, `java/lang/System->out:Ljava/io/PrintStream`）
  + ラベル（例: `tryStart`, `catchStart`）

特に，オペランドは JVM が受け付けるものを直接与えるのではなく，間に JAL が解釈するものを与えます。

## オペランドの種類

| 種類       | 説明                      | 例                               |
|----------|-------------------------|---------------------------------|
| `index`  | 定数プールのインデックス (16bit整数)  | `10`, `0x0A`                    |
| `byte`   | 8bit整数(-127 ~ 127)      | `-5`, `127`, `-0x01`,           |
| `short`  | 16bit整数(-32767 ~ 32767) | `300`, `-1024`, `0x01`          |
| `scalar` | スカラー値（整数，浮動小数点数，文字列など）  | `42`, `3.14`, `"Hello, World!"` |
| `branch` | 分岐先のラベルまたはオフセット         | `Label1`,                       |
| `local`  | ローカル変数テーブルのインデックスまたは名前  | `0`, `5`, `myLocalVariable1`    |
| `type`   | クラスや型の名前 (文字列)          | `I`, `D`, `Ljava/lang/String;`  |
| その他      | その他の特定のオペランド形式          | その命令の項で後述します。                   |

### `type`

type オペランドとは， タイプ・ディスクリプタと呼ばれるもので，JVM が型を識別するための文字列です。
これは以下のような形式で表されます：

| 型      | Java の型              | 説明                              |
|--------|----------------------|---------------------------------|
| `I`    | `int`                | 整数型                             |
| `J`    | `long`               | 長整数型                            |
| `F`    | `float`              | 浮動小数点型                          |
| `D`    | `double`             | 倍精度浮動小数点型                       |
| `Z`    | `boolean`            | 真偽値型                            |
| `B`    | `byte`               | 8ビット整数型                         |
| `C`    | `char`               | 16ビット文字型                        |
| `S`    | `short`              | 16ビット整数型                        |
| `V`    | `void`               | 戻り値なし                           |
| `L..;` | `Ljava/lang/Object;` | オブジェクト型（参照型）                    |
| `[`    | 配列型                  | 配列を表す。例えば `I` の配列は `[I` と表記される。 |

例：
+ `I` は `int` 型を表します。
+ `Ljava/lang/String;` は `java.lang.String` クラスのオブジェクト型を表します。
+ `[I` は `int` 型の配列を表します。
+ `[Ljava/lang/String;` は `java.lang.String` 型の配列を表します。
+ `[[I` は `int` 型の２次元配列を表します。

---

## 命令の例

```
iconst_0  // スタックに整数 0 をプッシュ
istore 1   // スタックの値をローカル変数テーブルのインデックス 1 にストア
```

## 命令の一覧

### この項の書式

#### `命令名 [オペランド1 [, オペランド2, ...]]`（`0x命令コード`）

命令の説明。 Lorem ipsum dolor sit amet, consectetur adipiscing elit.

```
..., 命令実行前のスタックアイテム(2), 命令実行前のスタックアイテム(1), 命令実行前のスタックアイテム(0)
-> ..., 命令実行後のスタックアイテム(2), 命令実行後のスタックアイテム(1), 命令実行後のスタックアイテム(0)
```

> [!WARNING] `{x, x2, x3}` という表記は，どれか１つを許容するということです。
> 例えば `lconst_{0, 1}` は `lconst_0` または `lconst_1` のどちらかを意味します。

---

### 目次

- [定数プッシュ](#定数プッシュ)
  * [`nop`](#nop-0x00)
  * [`aconst_null`](#aconst_null-0x01)
  * [`iconst_m1`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`iconst_0`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`iconst_1`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`iconst_2`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`iconst_3`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`iconst_4`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`iconst_5`](#iconst_m1-0-1-2-3-4-5-0x02---0x07)
  * [`lconst_0`](#lconst_0-1-0x09-0x0a)
  * [`lconst_1`](#lconst_0-1-0x09-0x0a)
  * [`fconst_0`](#fconst_0-1-2-0x0b-0x0c-0x0d)
  * [`fconst_1`](#fconst_0-1-2-0x0b-0x0c-0x0d)
  * [`fconst_2`](#fconst_0-1-2-0x0b-0x0c-0x0d)
  * [`dconst_0`](#dconst_0-1-0x0e-0x0f)
  * [`dconst_1`](#dconst_0-1-0x0e-0x0f)
  * [`bipush byte`](#bipush-byte-0x10)
  * [`sipush short`](#sipush-short-0x11)
  * [`ldc scalar`](#ldc-scalar-0x12)
  * [`ldc_w scalar`](#ldc_w-scalar-0x13)
  * [`ldc2_w scalar`](#ldc2_w-scalar-0x14)
- [ローカル変数操作/ロード](#ローカル変数操作ロード)
  * [`iload local`](#iload-local-0x15)
  * [`lload local`](#lload-local-0x16)
  * [`fload local`](#fload-local-0x17)
  * [`dload local`](#dload-local-0x18)
  * [`aload local`](#aload-local-0x19)
  * [`iload_0`](#iload_0-1-2-3-0x1a-0x1b-0x1c-0x1d)
  * [`iload_1`](#iload_0-1-2-3-0x1a-0x1b-0x1c-0x1d)
  * [`iload_2`](#iload_0-1-2-3-0x1a-0x1b-0x1c-0x1d)
  * [`iload_3`](#iload_0-1-2-3-0x1a-0x1b-0x1c-0x1d)
  * [`lload_0`](#lload_0-1-2-3-0x1e-0x1f-0x20-0x21)
  * [`lload_1`](#lload_0-1-2-3-0x1e-0x1f-0x20-0x21)
  * [`lload_2`](#lload_0-1-2-3-0x1e-0x1f-0x20-0x21)
  * [`lload_3`](#lload_0-1-2-3-0x1e-0x1f-0x20-0x21)
  * [`fload_0`](#fload_0-1-2-3-0x22-0x23-0x24-0x25)
  * [`fload_1`](#fload_0-1-2-3-0x22-0x23-0x24-0x25)
  * [`fload_2`](#fload_0-1-2-3-0x22-0x23-0x24-0x25)
  * [`fload_3`](#fload_0-1-2-3-0x22-0x23-0x24-0x25)
  * [`dload_0`](#dload_0-1-2-3-0x26-0x27-0x28-0x29)
  * [`dload_1`](#dload_0-1-2-3-0x26-0x27-0x28-0x29)
  * [`dload_2`](#dload_0-1-2-3-0x26-0x27-0x28-0x29)
  * [`dload_3`](#dload_0-1-2-3-0x26-0x27-0x28-0x29)
  * [`aload_0`](#aload_0-1-2-3-0x2a-0x2b-0x2c-0x2d)
  * [`aload_1`](#aload_0-1-2-3-0x2a-0x2b-0x2c-0x2d)
  * [`aload_2`](#aload_0-1-2-3-0x2a-0x2b-0x2c-0x2d)
  * [`aload_3`](#aload_0-1-2-3-0x2a-0x2b-0x2c-0x2d)
  * [`iaload`](#iaload-0x2e)
  * [`laload`](#laload-0x2f)
  * [`faload`](#faload-0x30)
  * [`daload`](#daload-0x31)
  * [`aaload`](#aaload-0x32)
  * [`baload`](#baload-0x33)
  * [`caload`](#caload-0x34)
  * [`saload`](#saload-0x35)
  * [`istore`](#istore-local-0x36)
  * [`lstore`](#lstore-local-0x37)
  * [`fstore`](#fstore-local-0x38)
  * [`dstore`](#dstore-local-0x39)
  * [`astore`](#astore-local-0x3a)
  * [`istore_0`](#istore_0-1-2-3-0x3b-0x3c-0x3d-0x3e)
  * [`istore_1`](#istore_0-1-2-3-0x3b-0x3c-0x3d-0x3e)
  * [`istore_2`](#istore_0-1-2-3-0x3b-0x3c-0x3d-0x3e)
  * [`istore_3`](#istore_0-1-2-3-0x3b-0x3c-0x3d-0x3e)
  * [`lstore_0`](#lstore_0-1-2-3-0x3f-0x40-0x41-0x42)
  * [`lstore_1`](#lstore_0-1-2-3-0x3f-0x40-0x41-0x42)
  * [`lstore_2`](#lstore_0-1-2-3-0x3f-0x40-0x41-0x42)
  * [`lstore_3`](#lstore_0-1-2-3-0x3f-0x40-0x41-0x42)
  * [`fstore_0`](#fstore_0-1-2-3-0x43-0x44-0x45-0x46)
  * [`fstore_1`](#fstore_0-1-2-3-0x43-0x44-0x45-0x46)
  * [`fstore_2`](#fstore_0-1-2-3-0x43-0x44-0x45-0x46)
  * [`fstore_3`](#fstore_0-1-2-3-0x43-0x44-0x45-0x46)
  * [`dstore_0`](#dstore_0-1-2-3-0x47-0x48-0x49-0x4a)
  * [`dstore_1`](#dstore_0-1-2-3-0x47-0x48-0x49-0x4a)
  * [`dstore_2`](#dstore_0-1-2-3-0x47-0x48-0x49-0x4a)
  * [`dstore_3`](#dstore_0-1-2-3-0x47-0x48-0x49-0x4a)
  * [`astore_0`](#astore_0-1-2-3-0x4b-0x4c-0x4d-0x4e)
  * [`astore_1`](#astore_0-1-2-3-0x4b-0x4c-0x4d-0x4e)
  * [`astore_2`](#astore_0-1-2-3-0x4b-0x4c-0x4d-0x4e)
  * [`astore_3`](#astore_0-1-2-3-0x4b-0x4c-0x4d-0x4e)
  * [`iastore`](#iastore-0x4f)
  * [`lastore`](#lastore-0x50)
  * [`fastore`](#fastore-0x51)
  * [`dastore`](#dastore-0x52)
  * [`aastore`](#aastore-0x53)
  * [`bastore`](#bastore-0x54)
  * [`castore`](#castore-0x55)
  * [`sastore`](#sastore-0x56)
  * [`pop`](#pop-0x57)
  * [`pop2`](#pop2-0x58)
  * [`dup`](#dup-0x59)
  * [`dup_x1`](#dup_x1-0x5a)
  * [`dup_x2`](#dup_x2-0x5b)
  * [`dup2`](#dup2-0x5c)
  * [`dup2_x1`](#dup2_x1-0x5d)
  * [`dup2_x2`](#dup2_x2-0x5e)
  * [`swap`](#swap-0x5f)
- [算術演算](#算術演算)
  * [`iadd`](#iadd-ladd-fadd-dadd-0x60-0x61-0x62-0x63)
  * [`ladd`](#iadd-ladd-fadd-dadd-0x60-0x61-0x62-0x63)
  * [`fadd`](#iadd-ladd-fadd-dadd-0x60-0x61-0x62-0x63)
  * [`dadd`](#iadd-ladd-fadd-dadd-0x60-0x61-0x62-0x63)
  * [`isub`](#isub-lsub-fsub-dsub-0x64-0x65-0x66-0x67)
  * [`lsub`](#isub-lsub-fsub-dsub-0x64-0x65-0x66-0x67)
  * [`fsub`](#isub-lsub-fsub-dsub-0x64-0x65-0x66-0x67)
  * [`dsub`](#isub-lsub-fsub-dsub-0x64-0x65-0x66-0x67)
  * [`imul`](#imul-lmul-fmul-dmul-0x68-0x69-0x6a-0x6b)
  * [`lmul`](#imul-lmul-fmul-dmul-0x68-0x69-0x6a-0x6b)
  * [`fmul`](#imul-lmul-fmul-dmul-0x68-0x69-0x6a-0x6b)
  * [`dmul`](#imul-lmul-fmul-dmul-0x68-0x69-0x6a-0x6b)
  * [`idiv`](#idiv-ldiv-fdiv-ddiv-0x6c-0x6d-0x6e-0x6f)
  * [`ldiv`](#idiv-ldiv-fdiv-ddiv-0x6c-0x6d-0x6e-0x6f)
  * [`fdiv`](#idiv-ldiv-fdiv-ddiv-0x6c-0x6d-0x6e-0x6f)
  * [`ddiv`](#idiv-ldiv-fdiv-ddiv-0x6c-0x6d-0x6e-0x6f)
  * [`irem`](#irem-lrem-frem-drem-0x70-0x71-0x72-0x73)
  * [`lrem`](#irem-lrem-frem-drem-0x70-0x71-0x72-0x73)
  * [`frem`](#irem-lrem-frem-drem-0x70-0x71-0x72-0x73)
  * [`drem`](#irem-lrem-frem-drem-0x70-0x71-0x72-0x73)
  * [`ineg`](#ineg-lneg-fneg-dneg-0x74-0x75-0x76-0x77)
  * [`lneg`](#ineg-lneg-fneg-dneg-0x74-0x75-0x76-0x77)
  * [`fneg`](#ineg-lneg-fneg-dneg-0x74-0x75-0x76-0x77)
  * [`dneg`](#ineg-lneg-fneg-dneg-0x74-0x75-0x76-0x77)
  * [`ishl`](#ishl-lshl-0x78-0x79)
  * [`lshl`](#ishl-lshl-0x78-0x79)
  * [`ishr`](#ishr-lshr-0x7a-0x7b)
  * [`lshr`](#ishr-lshr-0x7a-0x7b)
  * [`iushr`](#iushr-lushr-0x7c-0x7d)
  * [`lushr`](#iushr-lushr-0x7c-0x7d)
  * [`iand`](#iand-land-0x7e-0x7f)
  * [`land`](#iand-land-0x7e-0x7f)
  * [`ior`](#ior-lor-0x80-0x81)
  * [`ior`](#ior-lor-0x80-0x81)
  * [`ixor`](#ixor-lxor-0x82-0x83)
  * [`lxor`](#ixor-lxor-0x82-0x83)
  * [`iinc local const`](#iinc-local-const-0x84)
- [型変換](#型変換)
  * [`i2l`](#i2l-i2f-i2d-0x85-0x86-0x87)
  * [`i2f`](#i2l-i2f-i2d-0x85-0x86-0x87)
  * [`i2d`](#i2l-i2f-i2d-0x85-0x86-0x87)
  * [`l2i`](#l2i-l2f-l2d-0x88-0x89-0x8a)
  * [`l2f`](#l2i-l2f-l2d-0x88-0x89-0x8a)
  * [`l2d`](#l2i-l2f-l2d-0x88-0x89-0x8a)
  * [`f2i`](#f2i-f2l-f2d-0x8b-0x8c-0x8d)
  * [`f2l`](#f2i-f2l-f2d-0x8b-0x8c-0x8d)
  * [`f2d`](#f2i-f2l-f2d-0x8b-0x8c-0x8d)
  * [`d2i`](#d2i-d2l-d2f-0x8e-0x8f-0x90)
  * [`d2l`](#d2i-d2l-d2f-0x8e-0x8f-0x90)
  * [`d2f`](#d2i-d2l-d2f-0x8e-0x8f-0x90)
  * [`i2b`](#i2b-i2c-i2s-0x91-0x92-0x93)
  * [`i2c`](#i2b-i2c-i2s-0x91-0x92-0x93)
  * [`i2s`](#i2b-i2c-i2s-0x91-0x92-0x93)
- [比較と分岐](#比較と分岐)
  * [`lcmp`](#lcmp-0x94)
  * [`fcmpl`](#fcmpl-fcmpg-0x95-0x96)
  * [`fcmpg`](#fcmpl-fcmpg-0x95-0x96)
  * [`dcmpl`](#dcmpl-dcmpg-0x97-0x98)
  * [`dcmpg`](#dcmpl-dcmpg-0x97-0x98)
  * [`ifeq`](#ifeq-ifne-iflt-ifge-ifgt-ifle-label-0x99-0x9a-0x9b-0x9c-0x9d-0x9e)
  * [`ifne`](#ifeq-ifne-iflt-ifge-ifgt-ifle-label-0x99-0x9a-0x9b-0x9c-0x9d-0x9e)
  * [`iflt`](#ifeq-ifne-iflt-ifge-ifgt-ifle-label-0x99-0x9a-0x9b-0x9c-0x9d-0x9e)
  * [`ifge`](#ifeq-ifne-iflt-ifge-ifgt-ifle-label-0x99-0x9a-0x9b-0x9c-0x9d-0x9e)
  * [`ifgt`](#ifeq-ifne-iflt-ifge-ifgt-ifle-label-0x99-0x9a-0x9b-0x9c-0x9d-0x9e)
  * [`ifle`](#ifeq-ifne-iflt-ifge-ifgt-ifle-label-0x99-0x9a-0x9b-0x9c-0x9d-0x9e)
  * [`if_icmpeq`](#if_icmpeq-if_icmpne-if_icmplt-if_icmpge-if_icmpgt-if_icmple-label-0x9f-0xa0-0xa1-0xa2-0xa3-0xa4)
  * [`if_icmpne`](#if_icmpeq-if_icmpne-if_icmplt-if_icmpge-if_icmpgt-if_icmple-label-0x9f-0xa0-0xa1-0xa2-0xa3-0xa4)
  * [`if_icmplt`](#if_icmpeq-if_icmpne-if_icmplt-if_icmpge-if_icmpgt-if_icmple-label-0x9f-0xa0-0xa1-0xa2-0xa3-0xa4)
  * [`if_icmpge`](#if_icmpeq-if_icmpne-if_icmplt-if_icmpge-if_icmpgt-if_icmple-label-0x9f-0xa0-0xa1-0xa2-0xa3-0xa4)
  * [`if_icmpgt`](#if_icmpeq-if_icmpne-if_icmplt-if_icmpge-if_icmpgt-if_icmple-label-0x9f-0xa0-0xa1-0xa2-0xa3-0xa4)
  * [`if_icmple`](#if_icmpeq-if_icmpne-if_icmplt-if_icmpge-if_icmpgt-if_icmple-label-0x9f-0xa0-0xa1-0xa2-0xa3-0xa4)
  * [`if_acmpeq`](#if_acmpeq-if_acmpne-label-0xa5-0xa6)
  * [`if_acmpne`](#if_acmpeq-if_acmpne-label-0xa5-0xa6)
- [フロー制御](#フロー制御)
  * [`goto`](#goto-label-0xa7)
  * [`jsr`](#jsr-label-0xa8)
  * [`ret`](#ret-local-0xa9)
  * [`tableswitch`](#tableswitch--0xaa)
  * [`lookupswitch`](#lookupswitch--0xab)
  * [`ireturn`](#ireturn-0xac)
  * [`lreturn`](#lreturn-0xad)
  * [`freturn`](#freturn-0xae)
  * [`dreturn`](#dreturn-0xaf)
  * [`areturn`](#areturn-0xb0)
  * [`return`](#return-0xb1)
- [参照](#参照)
  * [`getstatic`](#getstatic-fieldref-0xb2)
  * [`putstatic`](#putstatic-fieldref-0xb3)
  * [`getfield`](#getfield-fieldref-0xb4)
  * [`putfield`](#putfield-fieldref-0xb5)
  * [`invokevirtual`](#invokevirtual-methodref-0xb6)
  * [`invokespecial`](#invokespecial-methodref-0xb7)
  * [`invokespecial`](#invokespecial-methodref-0xb7)
  * [`invokestatic`](#invokestatic-methodref-0xb8)
  * [`invokeinterface`](#invokeinterface-methodref-0xb9)
  * [`invokedynamic`](#invokedynamic-methodname-methoddescriptor-methodhandle-bootstraparg1-bootstraparg2--0xba)
  * [`new`](#new-classref-0xbb)
  * [`newarray`](#newarray-type-0xbc)
  * [`anewarray`](#anewarray-classref-0xbd)
  * [`arraylength`](#arraylength-0xbe)
  * [`athrow`](#athrow-0xbf)
  * [`checkcast`](#checkcast-classref-0xc0)
  * [`instanceof`](#instanceof-classref-0xc1)
  * [`monitorenter`](#monitorenter-0xc2)
  * [`monitorexit`](#monitorexit-0xc3)
- [拡張された命令](#拡張された命令)
  * [`wide`](#wide-0xc4)
  * [`multianewarray`](#multianewarray-classref-dimensions-0xc5)
  * [`ifnull`](#ifnull-label-0xc6)
  * [`ifnonnull`](#ifnonnull-label-0xc7)
  * [`goto_w`](#goto_w-label-0xc8)
  * [`jsr_w`](#jsr_w-label-0xc9)

### 定数プッシュ

#### `nop` (`0x00`)

なにもしません。これを実行してもスタックやローカル変数に影響はありません。

```
...
-> ...
```

#### `aconst_null` (`0x01`)

スタックに `null` をプッシュします。

```
...,
-> ..., null
```

#### `iconst_{m1, 0, 1, 2, 3, 4, 5}` (`0x02` - `0x07`)

スタックにそれぞれ整数 `-1`, `0`, `1`, `2`, `3`, `4`, `5` をプッシュします。

```
...,
-> ..., {-1, 0, 1, 2, 3, 4, 5}
```

+ `iconst_m1` は `-1` をプッシュします。
+ `iconst_0` は `0` をプッシュします。
+ `iconst_1` は `1` をプッシュします。
+ `iconst_2` は `2` をプッシュします。
+ `iconst_3` は `3` をプッシュします。
+ `iconst_4` は `4` をプッシュします。
+ `iconst_5` は `5` をプッシュします。

> [!NOTE]
> JVM では明確に型はが決まっていません。つまり，ここで push した値は `int` として扱われますが，
> 例えば `short` や `byte`, `char`, `boolean` としても扱うことができます。
> なぜなら，ここでプッシュした値はそれぞれの型の範囲を超えていないからです。

(`boolean` は `0` と `1` のみを許容します。この場合，前者は `false`，後者は `true` として扱われます。)

#### `lconst_{0, 1}` (`0x09`, `0x0A`)

スタックにそれぞれ整数 `0`, `1` を `long` 型としてプッシュします。

```
...,
-> ..., {0, 1}L
```

+ `lconst_0` は `0L` をプッシュします。
+ `lconst_1` は `1L` をプッシュします。

> [!TIP]
> Long と Double の定数は 64 ビットの値を表すため，スタックにプッシュするときは 2 つのスタックアイテムを使用します。
> ローカル変数の場合も同様で，この場合１スロット目にはその値が，２スロット目には `TOP` が入ります。

#### `fconst_{0, 1, 2}` (`0x0B`, `0x0C`, `0x0D`)

スタックにそれぞれ浮動小数点数 `0.0`, `1.0`, `2.0` を `float` 型としてプッシュします。

```
...,
-> ..., {0.0, 1.0, 2.0}F
```

+ `fconst_0` は `0.0F` をプッシュします。
+ `fconst_1` は `1.0F` をプッシュします。
+ `fconst_2` は `2.0F` をプッシュします。

#### `dconst_{0, 1}` (`0x0E`, `0x0F`)

スタックにそれぞれ浮動小数点数 `0.0`, `1.0` を `double` 型としてプッシュします。

```
...,
-> ..., {0.0, 1.0}D
```

+ `dconst_0` は `0.0D` をプッシュします。
+ `dconst_1` は `1.0D` をプッシュします。

> [!TIP]
> Double と Long の定数は 64 ビットの値を表すため，スタックにプッシュするときは 2 つのスタックアイテムを使用します。
> ローカル変数の場合も同様で，この場合１スロット目にはその値が，２スロット目には `TOP` が入ります。

#### `bipush byte` (`0x10`)

スタックに 8 ビット整数（`byte`）をプッシュします。
つまり `-128` から `127` までの値をスタックにプッシュします。

```
...,
-> ..., byte
```

> [!TIP]
> ここでプッシュする値が `-1` から `5` の範囲に収まる場合は `iconst_{m1, 0, 1, 2, 3, 4, 5}` を使うことを推奨します。
> これらの命令は，より短いバイトコードで表現でき，また JVM が解釈する際ももより高速で軽量です。

#### `sipush short` (`0x11`)

スタックに 16 ビット整数（`short`）をプッシュします。
つまり `-32768` から `32767` までの値をスタックにプッシュします。

```
...,
-> ..., short
```

> [!TIP]
> ここでプッシュする値が 8 ビット整数（`byte`）の範囲に収まる場合は `bipush` を使うことを推奨します。
> また，更に値が `-1` から `5` の範囲に収まる場合は `iconst_{m1, 0, 1, 2, 3, 4, 5}` を使うことを推奨します。
> これらの命令は，より短いバイトコードで表現でき，また JVM が解釈する際ももより高速で軽量です。

#### `ldc scalar` (`0x12`)

スタックに定数プールからスカラー値（整数，浮動小数点数，文字列など）をプッシュします。  
例えば `ldc "Hello, World!"` とすると，文字列をスタックにプッシュできます。
さらに `sipush` の範囲（`-32768` から `32767`）を超える整数もこの命令を使ってプッシュします。

```
...,
-> ..., scalar
```

> [!IMPORTANT]
> `ldc` は本来は定数プールから値を取得する命令ですが，JAL では定数プールを意図的に使用する必要はなく，
> プッシュする値をオペランドに指定することでより簡潔に表現できます。

#### `ldc_w scalar` (`0x13`)

[`ldc`](#ldc-scalar-0x12) と同様ですが，インデックスが 16 ビット（255）を超える場合に使用します。

```
...,
-> ..., scalar
```

> [!IMPORTANT]
> この命令を直接使用することはほとんどありません。なぜならば， JAL は定数プールのインデックスを自動的に管理するので，
> [`ldc`](#ldc-scalar-0x12) を使うだけで十分です。 [`ldc_w`](#ldc_w-scalar-0x13) や [`ldc2_w`](#ldc2_w-scalar-0x14) 
> への変換は JAL コンパイラが自動的に行います。

#### `ldc2_w scalar` (`0x14`)

[`ldc_w`](#ldc_w-scalar-0x13) と同様ですが，`long` または `double` 型の値をスタックにプッシュします。

```
...,
-> ..., scalar
```

> [!IMPORTANT]
> この命令を直接使用することはほとんどありません。なぜならば， JAL は定数プールのインデックスを自動的に管理するので，
> [`ldc`](#ldc-scalar-0x12) を使うだけで十分です。 [`ldc2_w`](#ldc2_w-scalar-0x14) への変換は自動で行われます。

### ローカル変数操作/ロード

#### `iload local` (`0x15`)

ローカル変数テーブルから整数値をスタックにロードします。

```
...,
-> ..., integer
```

> [!NOTE]
> `local` はローカル変数テーブルのインデックス**またはローカル変数の名前**を指定します。
> インデックスは `0` から始まり，ローカル変数の順番に対応します。
> ここで，メソッドに引数が有る場合は，それが順にローカル変数テーブルのインデックス `0`, `1`, ... に対応します。
> ですから，例えば `iload 0` はメソッドの最初の引数をロードしてスタックにプッシュします。

参考：ローカル変数への命名
```
istore_0 [->name0]
```

これはローカル変数テーブルのインデックス `0` に名前を付け，さらにスタック・トップにある整数値を保存します。

#### `lload local` (`0x16`)

ローカル変数テーブルから `long` 値をスタックにロードします。

```
...,
-> ..., long
```

#### `fload local` (`0x17`)

ローカル変数テーブルから `float` 値をスタックにロードします。

```
...,
-> ..., float
```

#### `dload local` (`0x18`)

ローカル変数テーブルから `double` 値をスタックにロードします。

```
...,
-> ..., double
```

#### `aload local` (`0x19`)

ローカル変数テーブルからオブジェクト参照をスタックにロードします。  
ここでロードできる値は， `null` を含めた任意のオブジェクト型です。
これには 配列 `[Ljava/lang/Object;` も含まれます。
```
...,
-> ..., object_reference
```

#### `iload_{0, 1, 2, 3}` (`0x1A`, `0x1B`, `0x1C`, `0x1D`)

ローカル変数テーブルから整数値をスタックにロードします。
これは [`iload`](#iload-local-0x15) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数をロードしてスタックにプッシュします。

例えば `iload_0` は `iload 0` と同じ意味です。

```
...,
-> ..., integer
```

#### `lload_{0, 1, 2, 3}` (`0x1E`, `0x1F`, `0x20`, `0x21`)

ローカル変数テーブルから `long` 値をスタックにロードします。
これは [`lload`](#lload-local-0x16) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数をロードしてスタックにプッシュします。
例えば `lload_0` は `lload 0` と同じ意味です。

```
...,
-> ..., long
```

#### `fload_{0, 1, 2, 3}` (`0x22`, `0x23`, `0x24`, `0x25`)

ローカル変数テーブルから `float` 値をスタックにロードします。
これは [`fload`](#fload-local-0x17) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数をロードしてスタックにプッシュします。
例えば `fload_0` は `fload 0` と同じ意味です。

```
...,
-> ..., float
```

#### `dload_{0, 1, 2, 3}` (`0x26`, `0x27`, `0x28`, `0x29`)

ローカル変数テーブルから `double` 値をスタックにロードします。
これは [`dload`](#dload-local-0x18) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数をロードしてスタックにプッシュします。
例えば `dload_0` は `dload 0` と同じ意味です。

```
...,
-> ..., double
```

#### `aload_{0, 1, 2, 3}` (`0x2A`, `0x2B`, `0x2C`, `0x2D`)

ローカル変数テーブルからオブジェクト参照をスタックにロードします。
これは [`aload`](#aload-local-0x19) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数をロードしてスタックにプッシュします。
例えば `aload_0` は `aload 0` と同じ意味です。

```
...,
-> ..., object_reference
```

#### `iaload` (`0x2E`)

スタックから配列の参照とインデックスを取り出し，その配列から整数値をロードしてスタックにプッシュします。  
整数の配列 `[I` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., integer
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `laload` (`0x2F`)

スタックから配列の参照とインデックスを取り出し，その配列から `long` 値をロードしてスタックにプッシュします。
64 ビット整数の配列 `[J` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., long
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `faload` (`0x30`)

スタックから配列の参照とインデックスを取り出し，その配列から `float` 値をロードしてスタックにプッシュします。
`float` の配列 `[F` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., float
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `daload` (`0x31`)

スタックから配列の参照とインデックスを取り出し，その配列から `double` 値をロードしてスタックにプッシュします。
`double` の配列 `[D` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., double
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `aaload` (`0x32`)

スタックから配列の参照とインデックスを取り出し，その配列からオブジェクト参照をロードしてスタックにプッシュします。
任意のオブジェクトの配列 `[Ljava/lang/Object;` や `[Ljava/lang/String;` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., object_reference
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `baload` (`0x33`)

スタックから配列の参照とインデックスを取り出し，その配列から `byte` 値をロードしてスタックにプッシュします。
`byte` の配列 `[B` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., byte
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `caload` (`0x34`)

スタックから配列の参照とインデックスを取り出し，その配列から `char` 値をロードしてスタックにプッシュします。
`char` の配列 `[C` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., char
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `saload` (`0x35`)

スタックから配列の参照とインデックスを取り出し，その配列から `short` 値をロードしてスタックにプッシュします。
`short` の配列 `[S` をスタックにあらかじめプッシュしておく必要があります。

```
..., array_reference, index
-> ..., short
```

> [!IMPORTANT]
> ロードする配列やそのインデックスは，オペランドではなくスタックから取得されます。


#### `istore local` (`0x36`)

ローカル変数テーブルに整数値をスタックから保存します。

```
..., integer
-> ...
```

> [!NOTE]
> `local` はローカル変数テーブルのインデックスまたは名前を指定します。
> インデックスは `0` から始まり，ローカル変数の順番に対応します。
> ここで，メソッドに引数が有る場合は，それが順にローカル変数テーブルのインデックス `0`, `1`, ... に対応します。
> ですから，例えば `istore 0` はメソッドの最初の引数をローカル変数テーブルに保存します。

#### `lstore local` (`0x37`)

ローカル変数テーブルに `long` 値をスタックから保存します。

```
..., long
-> ...
```

#### `fstore local` (`0x38`)

ローカル変数テーブルに `float` 値をスタックから保存します。

```
..., float
-> ...
```

#### `dstore local` (`0x39`)

ローカル変数テーブルに `double` 値をスタックから保存します。

```
..., double
-> ...
```

#### `astore local` (`0x3A`)

ローカル変数テーブルにオブジェクト参照をスタックから保存します。

```
..., object_reference
-> ...
```

#### `istore_{0, 1, 2, 3}` (`0x3B`, `0x3C`, `0x3D`, `0x3E`)

ローカル変数テーブルに整数値をスタックから保存します。
これは [`istore`](#istore-local-0x36) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数に保存します。
例えば `istore_0` は `istore 0` と同じ意味です。

```
..., integer
-> ...
```

#### `lstore_{0, 1, 2, 3}` (`0x3F`, `0x40`, `0x41`, `0x42`)

ローカル変数テーブルに `long` 値をスタックから保存します。
これは [`lstore`](#lstore-local-0x37) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数に保存します。
例えば `lstore_0` は `lstore 0` と同じ意味です。

```
..., long
-> ...
```

#### `fstore_{0, 1, 2, 3}` (`0x43`, `0x44`, `0x45`, `0x46`)

ローカル変数テーブルに `float` 値をスタックから保存します。
これは [`fstore`](#fstore-local-0x38) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数に保存します。
例えば `fstore_0` は `fstore 0` と同じ意味です。

```
..., float
-> ...
```

#### `dstore_{0, 1, 2, 3}` (`0x47`, `0x48`, `0x49`, `0x4A`)

ローカル変数テーブルに `double` 値をスタックから保存します。
これは [`dstore`](#dstore-local-0x39) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数に保存します。
例えば `dstore_0` は `dstore 0` と同じ意味です。

```
..., double
-> ...
```

#### `astore_{0, 1, 2, 3}` (`0x4B`, `0x4C`, `0x4D`, `0x4E`)

ローカル変数テーブルにオブジェクト参照をスタックから保存します。
これは [`astore`](#astore-local-0x3a) のショートカットで，それぞれインデックス `0`, `1`, `2`, `3` のローカル変数に保存します。
例えば `astore_0` は `astore 0` と同じ意味です。

```
..., object_reference
-> ...
```


#### `iastore` (`0x4F`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に整数値を保存します。

```
..., array_reference, index, integer
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `lastore` (`0x50`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に `long` 値を保存します。

```
..., array_reference, index, long
-> ...
```

> [!IMPORTANT]
>  保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `fastore` (`0x51`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に `float` 値を保存します。

```
..., array_reference, index, float
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `dastore` (`0x52`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に `double` 値を保存します。

```
..., array_reference, index, double
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `aastore` (`0x53`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列にオブジェクト参照を保存します。

```
..., array_reference, index, object_reference
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `bastore` (`0x54`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に `byte` 値を保存します。

```
..., array_reference, index, byte
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `castore` (`0x55`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に `char` 値を保存します。

```
..., array_reference, index, char
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

#### `sastore` (`0x56`)

スタックから配列の参照とインデックスおよび値を取り出し，その配列に `short` 値を保存します。

```
..., array_reference, index, short
-> ...
```

> [!IMPORTANT]
> 保存する配列やそのインデックスは，オペランドではなくスタックから取得されます。

### スタック操作

#### `pop` (`0x57`)

スタックのトップのアイテムを削除します。

```
..., item
-> ...
```

#### `pop2` (`0x58`)

スタックのトップの 2 つのアイテムを削除します。

```
..., item1, item2
-> ...
```

#### `dup` (`0x59`)

スタックのトップのアイテムを複製し，スタックのトップに再度プッシュします。

```
..., item
-> ..., item, item
```

#### `dup_x1` (`0x5A`)

スタックのトップのアイテムを複製し，そのアイテムをスタックの 2 番目にプッシュします。

```
..., item1, item2
-> ..., item2, item1, item2
```

#### `dup_x2` (`0x5B`)

スタックのトップのアイテムを複製し，そのアイテムをスタックの 3 番目にプッシュします。

```
..., item1, item2, item3
-> ..., item2, item3, item1, item2
```

#### `dup2` (`0x5C`)

スタックのトップのアイテム 2 つを複製し，スタックのトップに再度プッシュします。

```
..., item1, item2
-> ..., item1, item2, item1, item2
```

#### `dup2_x1` (`0x5D`)

スタックのトップのアイテム 2 つを複製し，そのアイテムをスタックの 3 番目にプッシュします。

```
..., item1, item2, item3
-> ..., item2, item3, item1, item2, item3
```

#### `dup2_x2` (`0x5E`)

スタックのトップのアイテム 2 つを複製し，そのアイテムをスタックの 4 番目にプッシュします。

```
..., item1, item2, item3, item4
-> ..., item3, item4, item1, item2, item3, item4
```

#### `swap` (`0x5F`)

スタックのトップの 2 つのアイテムを入れ替えます。

```
..., item1, item2
-> ..., item2, item1
```

### 算術演算

#### `{iadd, ladd, fadd, dadd}` (`0x60`, `0x61`, `0x62`, `0x63`)

スタックのトップの 2 つのアイテムを加算し，結果をスタックにプッシュします。

+ `iadd` (`0x60`) は整数の加算を行います。
+ `ladd` (`0x61`) は `long` の加算を行います。
+ `fadd` (`0x62`) は `float` の加算を行います。
+ `dadd` (`0x63`) は `double` の加算を行います。

つまり `value1 + value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{isub, lsub, fsub, dsub}` (`0x64`, `0x65`, `0x66`, `0x67`)

スタックのトップの 2 つのアイテムを減算し，結果をスタックにプッシュします。

+ `isub` (`0x64`) は整数の減算を行います。
+ `lsub` (`0x65`) は `long` の減算を行います。
+ `fsub` (`0x66`) は `float` の減算を行います。
+ `dsub` (`0x67`) は `double` の減算を行います。

つまり `value1 - value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{imul, lmul, fmul, dmul}` (`0x68`, `0x69`, `0x6A`, `0x6B`)

スタックのトップの 2 つのアイテムを乗算し，結果をスタックにプッシュします。

+ `imul` (`0x68`) は整数の乗算を行います。
+ `lmul` (`0x69`) は `long` の乗算を行います。
+ `fmul` (`0x6A`) は `float` の乗算を行います。
+ `dmul` (`0x6B`) は `double` の乗算を行います。

つまり `value1 * value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{idiv, ldiv, fdiv, ddiv}` (`0x6C`, `0x6D`, `0x6E`, `0x6F`)

スタックのトップの 2 つのアイテムを除算し，結果をスタックにプッシュします。

+ `idiv` (`0x6C`) は整数の除算を行います。
+ `ldiv` (`0x6D`) は `long` の除算を行います。
+ `fdiv` (`0x6E`) は `float` の除算を行います。
+ `ddiv` (`0x6F`) は `double` の除算を行います。

つまり `value1 / value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{irem, lrem, frem, drem}` (`0x70`, `0x71`, `0x72`, `0x73`)

スタックのトップの 2 つのアイテムを剰余演算し，結果をスタックにプッシュします。

+ `irem` (`0x70`) は整数の剰余演算を行います。
+ `lrem` (`0x71`) は `long` の剰余演算を行います。 
+ `frem` (`0x72`) は `float` の剰余演算を行います。
+ `drem` (`0x73`) は `double` の剰余演算を行います。

つまり `value1 % value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{ineg, lneg, fneg, dneg}` (`0x74`, `0x75`, `0x76`, `0x77`)

スタックのトップのアイテムを負にし，結果をスタックにプッシュします。

+ `ineg` (`0x74`) は整数の負を計算します。
+ `lneg` (`0x75`) は `long` の負を計算します。
+ `fneg` (`0x76`) は `float` の負を計算します。
+ `dneg` (`0x77`) は `double` の負を計算します。

つまり `-value` の結果 `result` をスタックにプッシュします。

```
..., item
-> ..., result
```

#### `{ishl, lshl}` (`0x78`, `0x79`)

スタックのトップの 2 つのアイテムを左シフトし，結果をスタックにプッシュします。

+ `ishl` (`0x78`) は整数の左シフトを行います。
+ `lshl` (`0x79`) は `long` の左シフトを行います。

つまり `value1 << value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{ishr, lshr}` (`0x7A`, `0x7B`)

スタックのトップの 2 つのアイテムを右シフトし，結果をスタックにプッシュします。

+ `ishr` (`0x7A`) は整数の右シフトを行います。
+ `lshr` (`0x7B`) は `long` の右シフトを行います。

つまり `value1 >> value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{iushr, lushr}` (`0x7C`, `0x7D`)

スタックのトップの 2 つのアイテムを符号なし右シフトし，結果をスタックにプッシュします。

+ `iushr` (`0x7C`) は整数の符号なし右シフトを行います。
+ `lushr` (`0x7D`) は `long` の符号なし右シフトを行います。

つまり `value1 >>> value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{iand, land}` (`0x7E`, `0x7F`)

スタックのトップの 2 つのアイテムをビットごとに論理積（AND）し，結果をスタックにプッシュします。

+ `iand` (`0x7E`) は整数のビットごとの論理積を行います。
+ `land` (`0x7F`) は `long` のビットごとの論理積を行います。

つまり `value1 & value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{ior, lor}` (`0x80`, `0x81`)

スタックのトップの 2 つのアイテムをビットごとに論理和（OR）を取り，結果をスタックにプッシュします。

+ `ior` (`0x80`) は整数のビットごとの論理和を行います。
+ `lor` (`0x81`) は `long` のビットごとの論理和を行います。

つまり `value1 | value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `{ixor, lxor}` (`0x82`, `0x83`)

スタックのトップの 2 つのアイテムをビットごとに排他的論理和（XOR）を取り，結果をスタックにプッシュします。

+ `ixor` (`0x82`) は整数のビットごとの排他的論理和を行います。
+ `lxor` (`0x83`) は `long` のビットごとの排他的論理和を行います。

つまり `value1 ^ value2` の結果 `result` をスタックにプッシュします。

```
..., item1, item2
-> ..., result
```

#### `iinc local const` (`0x84`)

スタックを使用せずに，ローカル変数テーブルの整数値を定数 `const` だけ増加させます。

```
..., local_variable
-> ..., local_variable + const
```

### 型変換

#### `{i2l, i2f, i2d}` (`0x85`, `0x86`, `0x87`)

スタックのトップの整数値をそれぞれ `long`, `float`, `double` に変換し，結果をスタックにプッシュします。

+ `i2l` (`0x84`) は整数を `long` に変換します。 
+ `i2f` (`0x85`) は整数を `float` に変換します。
+ `i2d` (`0x86`) は整数を `double` に変換します。

```
..., integer
-> ..., converted_value
```

#### `{l2i, l2f, l2d}` (`0x88`, `0x89`, `0x8A`)

スタックのトップの `long` 値をそれぞれ `int`, `float`, `double` に変換し，結果をスタックにプッシュします。

+ `l2i` (`0x87`) は `long` を整数に変換します。
+ `l2f` (`0x88`) は `long` を `float` に変換します。
+ `l2d` (`0x89`) は `long` を `double` に変換します。

```
..., long
-> ..., converted_value
```

#### `{f2i, f2l, f2d}` (`0x8B`, `0x8C`, `0x8D`)

スタックのトップの `float` 値をそれぞれ整数，`long`, `double` に変換し，結果をスタックにプッシュします。

+ `f2i` (`0x8A`) は `float` を整数に変換します。
+ `f2l` (`0x8B`) は `float` を `long` に変換します。
+ `f2d` (`0x8C`) は `float` を `double` に変換します。

```
..., float
-> ..., converted_value
```

#### `{d2i, d2l, d2f}` (`0x8E`, `0x8F`, `0x90`)

スタックのトップの `double` 値をそれぞれ整数，`long`, `float` に変換し，結果をスタックにプッシュします。

+ `d2i` (`0x8D`) は `double` を整数に変換します。
+ `d2l` (`0x8E`) は `double` を `long` に変換します。
+ `d2f` (`0x8F`) は `double` を `float` に変換します。

```
..., double
-> ..., converted_value
```

#### `{i2b, i2c, i2s}` (`0x91`, `0x92`, `0x93`)

スタックのトップの整数値をそれぞれ `byte`, `char`, `short` に変換し，結果をスタックにプッシュします。

+ `i2b` (`0x90`) は整数を `byte` に変換します。
+ `i2c` (`0x91`) は整数を `char` に変換します。
+ `i2s` (`0x92`) は整数を `short` に変換します。

```
..., integer
-> ..., converted_value
```

### 比較と分岐

#### `lcmp` (`0x94`)

スタックのトップの 2 つの `long` 値を比較し，結果をスタックにプッシュします。

比較の結果は次のようになります：

+ `0` は 2 つの値が等しいことを示します。
+ `1` は最初の値が 2 番目の値より大きいことを示します。
+ `-1` は最初の値が 2 番目の値より小さいことを示します。

```
..., long1, long2
-> ..., result
```

> [!NOTE]
> この命令は，`long1` と `long2` の比較を行った後にジャンプをするためによく使います。
> なぜならば， `long` 型は 64 ビットであり，通常の整数型としての比較+ジャンプ命令である `if_icmpeq` などが使用できないからです。
> そのために, `lcmp` 命令を使用して比較結果をスタックにプッシュし，その後にジャンプ命令を使用することが一般的です。

このとき，以下のようになります：
+ `long1 == long2`: `0`
+ `long1 > long2`: `1`
+ `long1 < long2`: `-1`

#### `{fcmpl, fcmpg}` (`0x95`, `0x96`)

スタックのトップの 2 つの `float` 値を比較し，結果をスタックにプッシュします。
比較の結果は次のようになります：
+ `0` は 2 つの値が等しいことを示します。
+ `1` は最初の値が 2 番目の値より大きいことを示します。
+ `-1` は最初の値が 2 番目の値より小さいことを示します。

> [!NOTE]
> `fcmpl` (`0x91`) は，値が NaN の場合に `-1` を返します。
> `fcmpg` (`0x92`) は，値が NaN の場合に `1` を返します。

```
..., float1, float2
-> ..., result
```

このとき，以下のようになります：
+ `float1 == float2`: `0`
+ `float1 > float2`: `1`
+ `float1 < float2`: `-1`

#### `{dcmpl, dcmpg}` (`0x97`, `0x98`)

スタックのトップの 2 つの `double` 値を比較し，結果をスタックにプッシュします。
比較の結果は次のようになります：
+ `0` は 2 つの値が等しいことを示します。
+ `1` は最初の値が 2 番目の値より大きいことを示します。
+ `-1` は最初の値が 2 番目の値より小さいことを示します。

> [!NOTE]
> `dcmpl` (`0x93`) は，値が NaN の場合に `-1` を返します。
> `dcmpg` (`0x94`) は，値が NaN の場合に `1` を返します。

```
..., double1, double2
-> ..., result
```

このとき，以下のようになります：
+ `double1 == double2`: `0`
+ `double1 > double2`: `1`
+ `double1 < double2`: `-1`

#### `{ifeq, ifne, iflt, ifge, ifgt, ifle} label` (`0x99`, `0x9A`, `0x9B`, `0x9C`, `0x9D`, `0x9E`)

スタックのトップの整数値を比較し，条件に応じて指定されたラベルにジャンプします。

+ `ifeq` (`0x99`) は，値が `0` の場合にジャンプします。
+ `ifne` (`0x9A`) は，値が `0` でない場合にジャンプします。
+ `iflt` (`0x9B`) は，値が負の数の場合にジャンプします。
+ `ifge` (`0x9C`) は，値が `0` 以上の場合にジャンプします。
+ `ifgt` (`0x9D`) は，値が正の数の場合にジャンプします。
+ `ifle` (`0x9E`) は，値が `0` 以下の場合にジャンプします。

```
..., integer
-> ... (jump)
```


#### `{if_icmpeq, if_icmpne, if_icmplt, if_icmpge, if_icmpgt, if_icmple} label` (`0x9F`, `0xA0`, `0xA1`, `0xA2`, `0xA3`, `0xA4`)

スタックのトップの 2 つの整数値を比較し，条件に応じて指定されたラベルにジャンプします。

+ `if_icmpeq` (`0x9F`）は，2 つの値が等しい場合にジャンプします。
+ `if_icmpne` (`0xA0`）は，2 つの値が等しくない場合にジャンプします。
+ `if_icmplt` (`0xA1`）は，最初の値が 2 番目の値より小さい場合にジャンプします。
+ `if_icmpge` (`0xA2`）は，最初の値が 2 番目の値以上の場合にジャンプします。
+ `if_icmpgt` (`0xA3`）は，最初の値が 2 番目の値より大きい場合にジャンプします。
+ `if_icmple` (`0xA4`）は，最初の値が 2 番目の値以下の場合にジャンプします。

```
..., integer1, integer2
-> ... (jump)
```

+ `if_icmpeq` (`0x9F`): `integer1 == integer2`
+ `if_icmpne` (`0xA0`): `integer1 != integer2`
+ `if_icmplt` (`0xA1`): `integer1 < integer2`
+ `if_icmpge` (`0xA2`): `integer1 >= integer2`
+ `if_icmpgt` (`0xA3`): `integer1 > integer2`
+ `if_icmple` (`0xA4`): `integer1 <= integer2`

の場合にジャンプします。

#### `{if_acmpeq, if_acmpne} label` (`0xA5`, `0xA6`)

スタックのトップの 2 つのオブジェクト参照を比較し，条件に応じて指定されたラベルにジャンプします。

+ `if_acmpeq` (`0x9B`) は，2 つのオブジェクト参照が同じオブジェクトを指している場合にジャンプします。
+ `if_acmpne` (`0x9C`) は，2 つのオブジェクト参照が異なるオブジェクトを指している場合にジャンプします。

```
..., object_reference1, object_reference2
-> ... (jump)
```

### フロー制御

#### `goto label` (`0xA7`)

スタックを使用せずに，オペランドで指定されたラベルに無条件でジャンプします。

```
..., item
-> ... (jump)
```

> [!WARNING]
> ジャンプ先のラベルは，同じメソッド内で定義されている必要があります。

#### `jsr label` (`0xA8`)

スタックを使用せずに，オペランドで指定されたラベルにジャンプし，戻りアドレスをスタックにプッシュします。
```
..., item
-> ..., item (jump)
```

> [!WARNING]
> ジャンプ先のラベルは，同じメソッド内で定義されている必要があります。

#### `ret local` (`0xA9`)

[`jsr`](#jsr-label-0xa8) 命令で保存された戻りアドレスを使用して，指定されたローカル変数にジャンプします。

```
..., item
-> ... (jump)
```

#### `tableswitch ...` (`0xAA`)

スタックのトップの整数値を使用して，連続して指定されたラベルにジャンプします。

書式：
```
tableswitch low_index {
  label1,
  label2, 
  ...
} 'default' default_label
```

`tableswitch` 命令は， `low_index` から始まる整数値の範囲を持つラベルのテーブルを定義します。
スタックのトップの整数値が `low_index` 以上で，テーブル内のラベルに対応するインデックスに一致する場合は，そのラベルにジャンプします。
例えば，`low_index` が `3` の場合， `label1` は `3` に対応し， `label2` は `4` に対応します。
このうちのどれにも一致しない場合は，デフォルトのジャンプ先 `default_label` にジャンプします。

例：
```
tableswitch 0 {
  label0,
  label1,
  label2
} default label3
```

このとき，スタック・トップの整数値が `0` の場合は `label0` にジャンプし，`1` の場合は `label1` にジャンプし，`2` の場合は `label2` にジャンプします。
このうちどれにも一致しない場合は `label3` にジャンプします。

```
..., integer
-> ... (jump)
```

#### `lookupswitch ...` (`0xAB`)

スタックのトップの整数値を使用して，離散して指定されたラベルにジャンプします。
書式：
```
lookupswitch {
  value1: label1,
  value2: label2,
  ...
  'default': default_label
}
```

`lookupswitch` 命令は，整数値とラベルのペアを定義します。
スタックのトップの整数値がこれらのペアのいずれかに一致する場合は，対応するラベルにジャンプします。
一致しない場合は，デフォルトのジャンプ先 `default_label` にジャンプします。

このとき, `default` のジャンプ先の指定は必須です。

例：
```
lookupswitch {
  1: label0,
  13: label1,
  21: label2
  default: label3
}
```

このとき，スタック・トップの整数値が `1` の場合は `label0` にジャンプし，`13` の場合は `label1` にジャンプし，`21` の場合は `label2` にジャンプします。
このうちどれにも一致しない場合は `label3` にジャンプします。

```
..., integer
-> ... (jump)
```

#### `ireturn` (`0xAC`)

スタックのトップの整数値を戻り値として返し，呼び出し元に制御を戻します。

```
..., integer
-> ... (return integer)
```

#### `lreturn` (`0xAD`)

スタックのトップの `long` 値を戻り値として返し，呼び出し元に制御を戻します。

```
..., long
-> ... (return long)
```

#### `freturn` (`0xAE`)

スタックのトップの `float` 値を戻り値として返し，呼び出し元に制御を戻します。

```
..., float
-> ... (return float)
```

#### `dreturn` (`0xAF`)

スタックのトップの `double` 値を戻り値として返し，呼び出し元に制御を戻します。

```
..., double
-> ... (return double)
```

#### `areturn` (`0xB0`)

スタックのトップのオブジェクト参照を戻り値として返し，呼び出し元に制御を戻します。

```
..., object_reference`
-> ... (return object_reference)
```

#### `return` (`0xB1`)

戻り値を返さずに，現在のメソッドから制御を戻します。

```
...
-> ... (return)
```

### 参照

#### `getstatic fieldRef` (`0xB2`)

スタックに静的フィールドの値をプッシュします。  
`fieldRef` はフィールドの参照で，次の形式を持ちます：
```
fieldRef = className '->` fieldName ':' fieldType
```
ここで，`className` はフィールドが属するクラスの完全修飾名で，`fieldName` はフィールドの名前，`fieldType` はフィールドの型を表します。  
`className` はスラッシュ（`/`）で区切られたパッケージ名とクラス名を持つ文字列で，
`fieldType` はタイプ・デスクリプタ（例えば `I` は整数型、`J` は `long` 型など）を表します。

```
...
-> ..., fieldValue
```

#### `putstatic fieldRef` (`0xB3`)

スタック・トップにある値を静的フィールドに値を保存します。

`fieldRef`については [`getstatic`](#getstatic-fieldref-0xb2) と同様です。

```
..., fieldValue
-> ...
```

#### `getfield fieldRef` (`0xB4`)

スタック・トップのオブジェクト参照からインスタンスフィールドの値を取得し，スタックにプッシュします。
`fieldRef` ついては [`getstatic`](#getstatic-fieldref-0xb2) と同様です。

```
..., object_reference
-> ..., fieldValue
```

#### `putfield fieldRef` (`0xB5`)

スタック・トップのオブジェクト参照からインスタンスフィールドに値を保存します。
`fieldRef` ついては [`getstatic`](#getstatic-fieldref-0xb2) と同様です。

```
..., object_reference, fieldValue
-> ...
```

#### `invokevirtual methodRef` (`0xB6`)

スタック・トップのオブジェクト参照からインスタンスメソッドを呼び出します。
`methodRef` はメソッドの参照で，次の形式を持ちます：
```
methodRef = (className '->')? methodName '(' parameterTypes ')' returnType
```
ここで，`className` はメソッドが属するクラスの完全修飾名で，`methodName` はメソッドの名前，
`parameterTypes` はメソッドの引数の型を表す文字列（タイプ・デスクリプタ）で，`returnType` はメソッドの戻り値の型を表します。

例えば `void main(String[] args)` メソッドは次のように表現されます：
```
mainMethodRef = "java/lang/System->main([Ljava/lang/String;)V"
```

>[!NOTE]
> `className` は省略可能で，省略した場合は現在のクラス（その命令があるクラス）が使用されます。

```
..., object_reference, [arg1, [arg2, ...]]
-> ..., returnValue
```

#### `invokespecial methodRef` (`0xB7`)

スタック・トップのオブジェクト参照から特別なインスタンスメソッドを呼び出します。
特別なメソッドとは，コンストラクタやスーパークラスのメソッドなどで，`<init>` という名前を持つメソッドです。

`methodRef` については [`invokevirtual`](#invokevirtual-methodref-0xb6) と同様です。

```
..., object_reference, [arg1, [arg2, ...]]
-> ..., returnValue
```

> [!WARNING]
> この命令を使用しても，クラスの `<clinit>` （クラス初期化子）メソッドは呼び出されません。 
> これはなぜなら， `<clinit>` メソッドはクラスが初期化されるときに JVM が自動的に呼び出すためです。

#### `invokestatic methodRef` (`0xB8`)

静的メソッドを呼び出して，呼び出して返された結果をスタックにプッシュします。
`methodRef` については [`invokevirtual`](#invokevirtual-methodref-0xb6) と同様です。

```
..., [arg1, [arg2, ...]]
-> ..., returnValue
```

#### `invokeinterface methodRef` (`0xB9`)

スタック・トップからインタフェースのメソッドを呼び出して，呼び出して返された結果をスタックにプッシュします。  
スタック・トップのオブジェクト参照は，そのインタフェースを実装したオブジェクトを指している必要があります。
`methodRef` については [`invokevirtual`](#invokevirtual-methodref-0xb6) と同様です。

```
..., object_reference, [arg1, [arg2, ...]]
-> ..., returnValue
```

#### `invokedynamic methodName methodDescriptor methodHandle [bootstrapArg1, [bootstrapArg2, ...]]` (`0xBA`)

`invokedynamic` 命令は動的メソッド呼び出しを行います。  
つまり， JVM が実行時にメソッドを解決して，動的にメソッドを呼び出します。
JVM は `Bootstrap Method` と呼ばれる特別なメソッドを使用して，動的メソッド呼び出しを解決します。
この命令では， `BootStrap Method` の参照と，それに必要な引数を指定します。

`methodName` はメソッドの名前で，`methodDescriptor` はメソッドの引数と戻り値の型を表す文字列（タイプ・デスクリプタ）です。
これは決して `Bootstrap Method` の名前ではありません。

`methodHandle` は `Bootstrap Method` の参照で，次の形式を持ちます：
```
methodHandle = 'MethodHandle|' invokeType '|' (className '->')? methodName '(' parameterTypes ')' returnType
invokeType = 'getfield' | 'getstatic' | 'putfield' | 'putstatic' | 'invokevirtual' 
             | 'invokespecial' | 'invokestatic' | 'invokeinterface'
```

ここで，`className` はメソッドが属するクラスの完全修飾名で，`methodName` はメソッドの名前，
`parameterTypes` はメソッドの引数の型を表す文字列（タイプ・デスクリプタ）で，`returnType` はメソッドの戻り値の型を表します。

> [!NOTE]
> クラス名 `className` は省略可能で，省略した場合は現在のクラス（その命令があるクラス）が使用されます。

さらに，`bootstrapArg1`, `bootstrapArg2`, ... は `Bootstrap Method` に渡される引数で，
型は `methodHandle`，`methodType`，`scalar` のいずれかです。

```
methodtype = 'MethodType|' methodDescriptor
scalar = integer | long | float | double | object_reference
```

スタックには呼び出すメソッドの引数をプッシュします。

```
..., [arg1, [arg2, ...]]
-> ..., returnValue
```

#### `new classRef` (`0xBB`)

新しいオブジェクトを作成し，その未初期化オブジェクトの参照をスタックにプッシュします。
`classRef` はクラスの参照で，クラスの完全修飾名をスラッシュ（`/`）で区切った文字列です。

例えば `java.lang.String` クラスの参照は `java/lang/String` となります。

```
..., classRef
-> ..., uninitialized_object_reference
```

> [!WARNING]
> ここでプッシュされるものは，未初期化のオブジェクトの参照ですから，そのままでは使用できません。
> オブジェクトを使用する前に，必ず初期化を行う必要があります。
> 初期化には [invokespecial](#invokespecial-methodref-0xb7) 命令を使用して
> そのオブジェクトのクラスのコンストラクタ `<init>()V` を呼び出す必要があります。

#### `newarray type` (`0xBC`)

新しい配列を作成し，その配列の参照をスタックにプッシュします。
`type` は配列の要素の型を表す整数値で，タイプ・デスクリプタを指定します。
次のような値が使用できます：
+ `B` (`0x04`) -> `byte[]`
+ `C` (`0x05`) -> `char[]`
+ `D` (`0x06`) -> `double[]`
+ `F` (`0x07`) -> `float[]`
+ `I` (`0x08`) -> `int[]`
+ `J` (`0x09`) -> `long[]`
+ `S` (`0x0A`) -> `short[]`
+ `Z` (`0x0B`) -> `boolean[]`

> [!WARNING]
> この命令では，オブジェクト型（`L...;`）および Void 型（`V`）の配列は作成できません。
> 特に，オブジェクト型の配列を作成する場合は，[`anewarray`](#anewarray-classref-0xbd) 命令を使用する必要があります。

スタックには配列の要素数を表す整数値をプッシュしておきます。

```
..., length
-> ..., array_reference
```

#### `anewarray classRef` (`0xBD`)

新しいオブジェクト型の配列を作成し，その配列の参照をスタックにプッシュします。
`classRef` は配列の要素の型を表すクラスの参照で，クラスの完全修飾名をスラッシュ（`/`）で区切った文字列です。
例えば `java.lang.String` クラスの参照は `java/lang/String` となります。
スタックには配列の要素数を表す整数値をプッシュしておきます。

```
..., length
-> ..., array_reference
```

#### `arraylength` (`0xBE`)

スタックのトップの配列の参照から配列の長さを取得し，スタックにプッシュします。

```
..., array_reference
-> ..., length
```

#### `athrow` (`0xBF`)

スタックのトップのオブジェクト参照を例外としてスローします。
ただし，このオブジェクト参照は例外クラスのインスタンス（`java/lang/Throwable` を継承したクラスのインスタンス）である必要があります。

```
..., exception_object_reference
-> (jump)
```

#### `checkcast classRef` (`0xC0`)

スタックのトップのオブジェクト参照が指定されたクラスのインスタンスであるかをチェックします。
もしそうであれば，そのオブジェクト参照をスタックにプッシュします。
違った場合は，`ClassCastException` をスローします。

`classRef` はクラスの参照で，クラスの完全修飾名をスラッシュ（`/`）で区切った文字列です。

```
..., object_reference
-> ..., object_reference (if cast is successful)
```

#### `instanceof classRef` (`0xC1`)

スタックのトップのオブジェクト参照が指定されたクラスのインスタンスであるかをチェックします。
もしそうであれば，`1` をスタックにプッシュし，そうでなければ `0` をスタックにプッシュします。
`classRef` はクラスの参照で，クラスの完全修飾名をスラッシュ（`/`）で区切った文字列です。

```
..., object_reference
-> ..., result (1 or 0)
```

#### `monitorenter` (`0xC2`)

スタックのトップのオブジェクト参照に対してモニターを取得します。
この命令は，スレッドがオブジェクトに対して排他制御を行うために使用されます。

```
..., object_reference
-> ..., object_reference (monitor acquired)
```

#### `monitorexit` (`0xC3`)

スタックのトップのオブジェクト参照に対してモニターを解放します。
この命令は，スレッドがオブジェクトに対して排他制御を解除するために使用されます。

```
..., object_reference
-> ..., object_reference (monitor released)
```


### 拡張された命令

#### `wide` (`0xC4`)

`wide` 命令は、他の命令のオペランドを拡張するために使用されます。
`wide` 命令は、次の命令と組み合わせて使用します：
+ `iload`, `lload`, `fload`, `dload`, `aload`
+ `istore`, `lstore`, `fstore`, `dstore`, `astore`
+ `ret`
+ `iinc`

`wide` 命令は、これらの命令のオペランドを 16 ビットから 32 ビットに拡張します。
例えば、`iload` 命令は通常 8 ビットのインデックスを使用しますが、`wide` 命令と組み合わせることで 16 ビットのインデックスを使用できるようになります。

例：
```
wide iload 256
```

この命令は、ローカル変数テーブルのインデックス `256` の整数値をスタックにプッシュします。

```
..., item
-> ..., item
```

> [!NOTE]
> `wide` 命令は、Java 1.6 以降で導入された命令であり、古いバージョンの Java ではサポートされていません。

> [!WARNING]
> JAL では， wide 命令を明示的に使用する必要はありません。
> JAL コンパイラは，ローカル変数テーブルのインデックスを 16 ビットから 32 ビットに拡張するための `wide` 命令を自動的に挿入します。

#### `multianewarray classRef dimensions` (`0xC5`)

`multianewarray` 命令は、多次元配列を作成するために使用されます。
`classRef` は配列の要素の型を表すクラスの参照で，クラスの完全修飾名をスラッシュ（`/`）で区切った文字列です。
`dimensions` は配列の次元数を表す整数値です。

スタックには各次元の配列の要素数を表す整数値をプッシュしておきます。

```
..., [length1, length2, ..., lengthN]
-> ..., array_reference
```

> [!NOTE]
> `multianewarray` 命令は、Java 1.6 以降で導入された命令であり、古いバージョンの Java ではサポートされていません。

#### `ifnull label` (`0xC6`)

`ifnull` 命令は、スタックのトップのオブジェクト参照が `null` であるかをチェックし、`null` の場合に指定されたラベルにジャンプします。

```
..., object_reference
-> ... (jump if object_reference is null)
```

> [!NOTE]
> `ifnull` 命令は、Java 1.6 以降で導入された命令であり、古いバージョンの Java ではサポートされていません。

#### `ifnonnull label` (`0xC7`)

`ifnonnull` 命令は、スタックのトップのオブジェクト参照が `null` でないかをチェックし、`null` でない場合に指定されたラベルにジャンプします。

```
..., object_reference
-> ... (jump if object_reference is not null)
```

> [!NOTE]
> `ifnonnull` 命令は、Java 1.6 以降で導入された命令であり、古いバージョンの Java ではサポートされていません。


#### `goto_w label` (`0xC8`)

`goto_w` 命令は、指定されたラベルに無条件でジャンプします。
`goto_w` 命令は、`goto` 命令と同様ですが、ラベルのオフセットが 16 ビットではなく 32 ビットであるため、より大きなジャンプが可能です。

```
..., item
-> ... (jump)
```

> [!NOTE]
> `goto_w` 命令は、Java 1.6 以降で導入された命令であり、古いバージョンの Java ではサポートされていません。
 
> [!WARNING]
> JAL では， `goto_w` 命令を明示的に使用する必要はありません。
> JAL コンパイラは，ラベルのオフセットが 16 ビットを超える場合に自動的に `goto_w` 命令を使用します。

#### `jsr_w label` (`0xC9`)

`jsr_w` 命令は、指定されたラベルにジャンプし、戻りアドレスをスタックにプッシュします。
`jsr_w` 命令は、`jsr` 命令と同様ですが、ラベルのオフセットが 16 ビットではなく 32 ビットであるため、より大きなジャンプが可能です。

```
..., item
-> ..., item (jump)
```

> [!NOTE]
> `jsr_w` 命令は、Java 1.6 以降で導入された命令であり、古いバージョンの Java ではサポートされていません。

> [!WARNING]
> JAL では， `jsr_w` 命令を明示的に使用する必要はありません。
> JAL コンパイラは，ラベルのオフセットが 16 ビットを超える場合に自動的に `jsr_w` 命令を使用します。

