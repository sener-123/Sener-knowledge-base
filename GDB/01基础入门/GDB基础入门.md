# GDB 基础入门

## 编译 Debug 版本

要进行 GDB 调试，必须编译 Debug 版本，在 gcc 后面添加 `-g` 选项。

```bash
# 基础编译
gcc -g main.c -o main

# 推荐：关闭优化，调试更加精准
gcc -g -O0 main.c -o main
```

## 启动 GDB

```bash
gdb 程序名字（Debug版本）
```

示例：

```bash
gdb ./main
```

启动后会进入 `(gdb)` 提示符环境。

## 退出 GDB

```gdb
quit
# 或简写
q
```

## 核心命令速览

因为 GDB 是在 Linux 环境下的纯命令行调试器，所以会有很多指令。下表是最常用的核心命令：

| 命令 | 全称 | 功能 | 类比 |
|------|------|------|------|
| `l` | list | 显示源码，每次 10 行 | — |
| `r` | run | 运行程序 | F5 |
| `b` | breakpoint | 打断点 | — |
| `info b` | info breakpoints | 查看断点信息 | — |
| `n` | next | 逐过程（不进入函数） | F10 |
| `s` | step | 逐语句（进入函数内部） | F11 |
| `c` | continue | 运行到下一个断点 | F5 |
| `p` | print | 打印变量值 | — |
| `bt` | backtrace | 查看函数调用栈 | — |
| `d` | delete | 删除断点 | — |
| `q` | quit | 退出 GDB | — |

## 继续学习

- [[GDB/02断点管理/断点详解\|断点管理详解]] —— 深入掌握断点的各种用法
- [[GDB/03调试执行控制/执行控制与函数调试\|执行控制与函数调试]] —— 单步、跳过、运行控制
