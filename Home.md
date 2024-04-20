Welcome to the MyDisassembler wiki!

x86-64の命令は一般的に以下のような構成となっている。

```
|prefix | REX prefix  |     opecode      |   ModR/M    |   SIB       |     address offset     |      immediate         |
|-------|-------------|------------------|-------------|-------------|------------------------|------------------------|
|       | 0 or 1 byte | 1, 2, or 3 bytes | 0 or 1 byte | 0 or 1 byte | 0, 1, 2, 3, or 4 bytes | 0, 1, 2, 3, or 4 bytes |
```

転送命令では、転送元が右側、転送先の左側に来る。

```
    mov   rax, 1234567890          ; rax = 1234567890
    mov   rax, [rsi + rdi * 4]     ; rax = Memory[rsi + rdi * 4]
    mov   rax, rbx                 ; rax = rbx
    mov   [rsi + rdi * 4], rax     ; Memory[rsi + rdi * 4] = rax
```

演算命令では、左側に結果が格納される。

```
    add   rax, 1234567890          ; rax = rax + 1234567890
    add   rax, [rsi + rdi * 4]     ; rax = rax + Memory[rsi + rdi * 4]
    add   rax, rbx                 ; rax = rax + rbx
    add   [rsi + rdi * 4], rax     ; Memory[rsi + rdi * 4] = Memory[rsi + rdi * 4] + rax
```

メモリアドレスは、`ベースレジスタ + インデックスレジスタ * スケール + 定数`という形式で指定することができる。

### REX Prefix

```
bit   |0|1|2|3|
------|-|-|-|-|
field |B|X|R|W|
```


```
フィールド名 | ビット位置 | 定義
------------|-----------|-----------------------------------------------------------------
         B  |         0 | ModRM の r/m、SIB の base、またはオペコードのregの各フィールドの拡張
         X  |         1 | SIB のindex フィールドの拡張
         R  |         2 | ModRM のreg フィールドの拡張
         W  |         3 | 0 = デフォルトのオペランドサイズ、1 = 64 ビットのオペランド・サイズ
```

### ModR/M (Mode Register Memory)

ModR/Mはオペコードの直後においてレジスタとアドレッシングモードを指定するための1バイトのデータ。

```
bit   |0|1|2|3|4|5|6|7|
-----------------------
field | r/m | reg |mod|
-----------------------
rex   |  b  |  r  |   |
```

- reg

オペランドのレジスタを指定する3ビットのフィールド。R8からR15のレジスタを指定する場合は、REXプレフィックスのRフィールドの指定が必要。


| reg | レジスタ (rex.r = 0) | レジスタ (rex.r = 1) |
| --- | --- | --- |
| 000 | RAX | R8  |
| 001 | RCX | R9  |
| 010 | RDX | R10 |
| 011 | RBX | R11 | 
| 100 | RSP | R12 |
| 101 | RBP | R13 |
| 110 | RSI | R14 |
| 111 | RDI | R15 |

- modとr/m

modフィールドの2ビット、r/mフィールドの3ビット、REXプレフィックスのBフィールドの1ビットの合計6ビットを用いて、64種類のアドレッシングモードの指定を行う。



## Useful Resources

- [x86_64 機械語入門](https://tanakamura.github.io/pllp/docs/x8664_language.html)
- [x86 アセンブリ言語](https://doomo.main.jp/x86asm/%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E5%85%A5%E9%96%80.htm)
- [Linux で64bitアセンブリプログラミング](https://www.mztn.org/lxasm64/amd00.html)