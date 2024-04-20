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

modが11の場合は直悦レジスタを指定することを意味し、転送や計算の対象がレジスタとある。modがそれ以外の場合は、指定されたメモリアドレスが格納しチエルデータが転送や計算の対象となる。

x86-64では、RIP相対アドレッシングによって、次ん尾命令を示すプログラムカウンタとの相対値でアドレスを指定することが、ModR/Mを使うすべての命令で可能になっている。データ位置をこのようなRIP相対アドレッシングで指定した場合、メモリ中のどこにプログラムを配置してもプログラム自身を圓光する必要が生じない。

|                |     |                |     mod       |                |     |
|----------------|-----|----------------|---------------|----------------|-----|
|                |     | 00             | 01            | 10             | 11  |
|                | 000 | [RAX]          | [RAX + disp8] | [RAX + disp32] | RAX |
|                | 001 | [RCX]          | [RCX + disp8] | [RCX + disp32] | RCX |
|                | 010 | [RDX]          | [RDX + disp8] | [RDX + disp32] | RDX |
|r/m (rex.b = 0) | 011 | [RBX]          | [RBX + disp8] | [RBX + disp32] | RBX |
|                | 100 | [SIB]          | [SIB + disp8] | [SIB + disp32] | RSP |
|                | 101 | [RIP + disp32] | [RBP + disp8] | [RBP+ disp32]  | RBP |
|                | 110 | [RSI]          | [RSI + disp8] | [RSI + disp32] | RSI |
|                | 111 | [RDI]          | [RDI + disp8] | [RDI + disp32] | RDI |

|                |     |                |     mod       |                |     |
|----------------|-----|----------------|---------------|----------------|-----|
|                |     | 00             | 01            | 10             | 11  |
|                | 000 | [R8]           | [R8 + disp8]  | [R8 + disp32]  | R8  |
|                | 001 | [R9]           | [R9 + disp8]  | [R9+ disp32]   | R9  |
|                | 010 | [R10]          | [R10 + disp8] | [R10 + disp32] | R10 |
|r/m (rex.b = 1) | 011 | [R11]          | [R11 + disp8] | [R11 + disp32] | R11 |
|                | 100 | [SIB]          | [SIB + disp8] | [SIB + disp32] | R12 |
|                | 101 | [RIP + disp32] | [R13 + disp8] | [R13+ disp32]  | R13 |
|                | 110 | [R14]          | [R14 + disp8] | [R14 + disp32] | R14 |
|                | 111 | [R15]          | [R15 + disp8] | [R15 + disp32] | R15 |

## Useful Resources

- [x86_64 機械語入門](https://tanakamura.github.io/pllp/docs/x8664_language.html)
- [x86 アセンブリ言語](https://doomo.main.jp/x86asm/%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E5%85%A5%E9%96%80.htm)
- [Linux で64bitアセンブリプログラミング](https://www.mztn.org/lxasm64/amd00.html)