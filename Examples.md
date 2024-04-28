## オペランドを取らない命令

```assembly
        .globl main

main:
        nop
        ret
```

```
\x90\xc3\
```

```bash
0000000000000000 <main>:
   0:   90                      nop
   1:   c3                      ret
```



## 即値をオペランドに取る命令

## オペランドにメモリを直接指定