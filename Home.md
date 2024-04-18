Welcome to the MyDisassembler wiki!

x86-64の命令は一般的に以下のような構成となっている。

```
|prefix | REX prefix  |     opecode      |   ModR/M    |   SIB       |     address offset     |      immediate         |
------------------------------------------------------------------------------------------------------------------------
|       | 0 or 1 byte | 1, 2, or 3 bytes | 0 or 1 byte | 0 or 1 byte | 0, 1, 2, 3, or 4 bytes | 0, 1, 2, 3, or 4 bytes |
```
## Useful Resources

- [x86_64 機械語入門](https://tanakamura.github.io/pllp/docs/x8664_language.html)
- [x86 アセンブリ言語](https://doomo.main.jp/x86asm/%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E5%85%A5%E9%96%80.htm)
- [Linux で64bitアセンブリプログラミング](https://www.mztn.org/lxasm64/amd00.html)