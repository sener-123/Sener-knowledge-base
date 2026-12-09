
要进行GDB调试，必须要编译他的Debug版本。在gcc后面添加-g选项。

进入Debug使用`gdb 程序名字（Debug版本）`

 指令集汇总 
因为这个调试器是在Linux环境下的，是纯命令行模式，所以会有很多的指令，做好心里准备😢

注：（）括号里面是该指令的全称 
💜  l(list) 行号/函数名 —— 显示对应的code，每次10行

💜r(run) —— F5【无断点直接运行、有断点从第一个断点处开始运行】

💜b(breakpoint) + 行号 —— 在那一行打断点

💜b 源文件：函数名 —— 在该函数的第一行打上断点

💜b 源文件：行号 —— 在该源文件中的这行加上一个断点吧

💜info b —— 查看断点的信息
breakpoint already hit 1 time【此断点被命中一次】
💜d(delete) + 当前要删除断点的编号 —— 删除一个断点【不可以d + 行号】

若当前没有跳出过gdb，则断点的编号会持续累加
💜d + breakpoints —— 删除所有的断点

💜disable b(breakpoints) —— 使所有断点无效【默认缺省】

💜enable b(breakpoints) —— 使所有断点有效【默认缺省】

💜disable b(breakpoint) + 编号 —— 使一个断点无效【禁用断点】

💜enable b(breakpoint) + 编号 —— 使一个断点有效【开启断点】

相当于VS中的空断点
💜enable breakpount —— 使一个断点有效【开启断电】

💜n(next) —— 逐过程【相当于F10，为了查找是哪个函数出错了】

💜s(step) —— 逐语句【相当于F11，】

💜bt —— 看到底层函数调用的过程【函数压栈】

💜set var —— 修改变量的值

💜p(print) 变量名 —— 打印变量值

💜display —— 跟踪查看一个变量，每次停下来都显示它的值【变量/结构体…】

💜undisplay + 变量名编号 —— 取消对先前设置的那些变量的跟踪

排查问题三剑客🗡
💜until + 行号 —— 进行指定位置跳转，执行完区间代码

💜finish —— 在一个函数内部，执行到当前函数返回，然后停下来等待命令

💜c(continue) —— 从一个断点处，直接运行至下一个断点处【VS下不断按F5】


使用gdb工具，当main.c比较长有什么好办法在调试的时候看main.c并打断点，并且想要到对应函数执行到对应函数将对应函数全部显示出来。用户应该怎么做

# GDB 调试长 main.c 实用方案（断点 + 快速查看函数 + 显示完整函数）

## 一、前提：编译必须带调试信息

编译时必须加 `-g` 参数，否则 GDB 看不到源码、无法按行打断点：

bash

运行

```
gcc -g main.c -o main
# 推荐优化关闭，调试更精准
gcc -g -O0 main.c -o main
```

## 二、长 main.c 常用核心操作

### 1. 打开源码文件，快速查看代码

#### 方式 1：GDB 内部查看整个文件

gdb

```
# 查看整个main.c源码，默认一次显示20行
list main.c:1
# 持续按回车，会向下翻页显示后续代码
# 查看指定行号附近代码
list main.c:100
# 查看指定函数所在代码（最常用）
list 函数名
# 例：查看 test_func 函数
list test_func
```

#### 方式 2：设置一次显示更多行数（长文件更舒服）

gdb

```
# 一次显示50行源码
set listsize 50
# 永久生效可写到 ~/.gdbinit 里，每次启动自动加载
echo "set listsize 50" >> ~/.gdbinit
```

### 2. 精准打断点（三种方式，适配长文件）

#### ① 按行号打断点（知道行号时）

gdb

```
b main.c:150
# 简写
break main.c:150
```

#### ② 按函数名打断点（最推荐，不用记行号）

gdb

```
# 直接在函数入口打断点
b test_func
break test_func
```

#### ③ 条件断点（满足条件才停下）

gdb

```
# i==10 时在 test_func 停下
b test_func if i==10
```

### 3. 执行到目标函数，并完整显示整个函数代码

#### 步骤流程

1. 启动程序：

gdb

```
gdb ./main
run
```

2. 在目标函数入口打断点：

gdb

```
b test_func
```

3. 程序运行触发断点，停在函数第一行：

gdb

```
run
```

4. **完整显示整个函数代码**（两种命令）

gdb

```
# 方式1：list 函数名，会自动打印整个函数范围
list test_func

# 方式2：info 查看函数地址范围，再完整打印
info line test_func
# 拿到函数首尾行号后，直接打印整段源码
list 首行号,尾行号
```

#### 快速连续执行命令组合（一键流程）

gdb

```
b test_func
run
list test_func
```

## 三、进阶优化（长 main.c 必用）

### 1. 查看当前所有断点

gdb

```
info breakpoints
# 简写
i b
```

### 2. 清屏，界面更清爽

gdb

```
shell clear
```

### 3. 查找代码（GDB 内置搜索，长文件神器）

gdb

```
# 向前搜索关键字
search "关键字"
# 向后搜索
reverse-search "关键字"
# 例：搜索变量定义
search "int buf"
```

### 4. 配合外部编辑器，边看边调试（最高效方案）

长文件不建议纯靠 GDB 看代码，推荐：

1. 用 VSCode / Vim 打开 `main.c`，看行号、看代码逻辑；
2. GDB 里直接用行号 / 函数名打断点：
    
    gdb
    
    ```
    b main.c:行号
    ```
    
3. GDB 只负责调试流程，编辑器负责看完整代码，效率最高。

## 四、完整示例流程

bash

运行

```
# 编译
gcc -g -O0 main.c -o main
# 进入gdb
gdb ./main
```

gdb

```
# 设置一次显示50行
set listsize 50
# 在func_test函数打断点
b func_test
# 运行程序
run
# 停下后，完整打印整个func_test函数
list func_test
# 继续单步调试
n
s
```

需要我给你一份可直接复制的 **GDB 常用调试命令速查表** 吗？

用户有以下几个问题： 1.当用户需要长期在一段代码处设立断点，应该怎么做才能合理 2.当是一个大项目时，一个文件包含很多头文件等依赖，gdb应该怎么做，并且怎么做才能更自动化

# 一、长期固定断点：合理配置方案（不用每次进 GDB 重复敲命令）

核心思路：**把断点、配置写进 gdb 脚本，启动自动加载，一次配置永久生效**

## 1. 全局永久断点（所有项目都生效）

在用户家目录创建 `.gdbinit`，每次启动 gdb 自动执行

bash

运行

```
# Linux/macOS
vim ~/.gdbinit
```

写入内容示例：

gdb

```
# 调试基础配置
set listsize 60
set print pretty on
set print array on

# 长期固定断点，格式：b 文件名:行号 或 b 函数名
break main.c:200
break handle_data
break parse_config if ret < 0

# 可选：断点自动执行命令（断点停下后自动打印变量）
commands 1
  print buffer_len
  print ret
end
```

- `commands 断点编号`：断点触发后自动执行命令，适合长期监控变量
- 后续启动任意程序，这些断点**自动存在**

## 2. 项目专属断点（只对当前项目生效，推荐）

全局配置容易混乱，大项目优先**项目级 gdb 脚本**

### 步骤

1. 在项目根目录新建调试脚本，例如 `debug.gdb`

gdb

```
# debug.gdb
set listsize 60
set print pretty on

# 项目专属长期断点
break src/main.c:128
break src/uart.c:recv_data
break protocol.c:check_packet

# 断点自动执行打印
commands 2
  print recv_buf
  print len
end
```

2. 启动 gdb 时加载脚本，两种方式：

bash

运行

```
# 方式1：启动时加载
gdb ./app -x debug.gdb

# 方式2：进入gdb后加载
(gdb) source debug.gdb
```

## 3. 断点持久化进阶：保存 / 加载断点

如果临时新增断点，想下次调试继续用：

gdb

```
# 保存当前所有断点配置到文件
save breakpoints breakpoints.gdb

# 下次调试加载
source breakpoints.gdb
```

## 4. 长期断点使用原则（合理规范）

1. **按函数名打断点，不要死绑行号**：代码一修改行号就失效，`b func_name` 永远稳定；
2. 不用的断点及时禁用，不要删除：
    
    gdb
    
    ```
    # 禁用断点1
    disable 1
    # 启用断点1
    enable 1
    ```
    
3. 重要断点添加注释，方便后期管理
    
    gdb
    
    ```
    break main.c:300 comment 数据包异常检测断点
    ```
    

---

# 二、大型多文件项目 + 多头文件依赖：GDB 调试方案 + 自动化

## 核心问题

大项目由 Makefile/CMake 编译，包含大量 `.c`、`.h`，依赖层级复杂，GDB 默认需要手动指定文件，效率极低。

## 方案 1：编译时统一加入调试信息（最基础前提）

### Makefile 项目修改

在 CFLAGS 里统一加上 `-g -O0`，全局所有源文件都会带调试符号

makefile

```
CFLAGS += -g -O0 -Wall
```

### CMake 项目修改

在 `CMakeLists.txt` 开启调试模式

cmake

```
set(CMAKE_BUILD_TYPE Debug)
# 或者手动添加编译选项
add_compile_options(-g -O0)
```

**作用**：GDB 能自动识别所有源文件，不用手动加载源码。

## 方案 2：GDB 自动搜索源码路径（解决头文件 / 多目录找不到源码问题）

大项目源码分散在 `src/`、`driver/`、`protocol/` 多个目录，GDB 默认找不到其他目录的 `.c`，需要添加源码搜索路径。

### 手动添加源码路径（单次生效）

gdb

```
# 添加单个源码目录
directory src
directory driver
directory protocol

# 一次性添加多个目录，用空格分隔
dir src driver protocol utils
```

### 自动化方案：写入项目 gdb 脚本（永久生效）

把源码路径配置写进前面的 `debug.gdb`，启动自动加载

gdb

```
# debug.gdb 补充内容
# 自动添加所有源码根目录
directory ./src
directory ./driver
directory ./utils
directory ./protocol

# 递归添加所有子目录（GDB 7.8+支持，一键加载全部源码）
directory -r ./
```

> `-r` 代表递归遍历当前目录下所有子文件夹，适合结构复杂的大项目。

## 方案 3：完全自动化一键调试脚本（最推荐，大型项目必备）

写一个 shell 脚本，**一键完成：编译 → 启动 gdb → 加载断点脚本 → 加载源码路径**，全程不用手动敲命令。

### 一键调试脚本 `debug.sh`

bash

运行

```
#!/bin/bash
# 1. 编译项目（可替换为make/cmake命令）
make clean
make CFLAGS="-g -O0"

# 2. 启动gdb并加载自动化脚本
gdb ./build/app -x debug.gdb
```

### 赋予执行权限

bash

运行

```
chmod +x debug.sh
./debug.sh
```

执行后直接进入调试环境，**断点、源码路径、显示配置全部自动生效**。

## 方案 4：CMake 项目更高级自动化（推荐）

CMake 可以直接生成 gdb 调试配置，结合 VSCode/CLion 可以图形化调试，底层依然使用 gdb。

bash

运行

```
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j4
gdb ./可执行文件
```

## 大项目 GDB 常用高级命令（解决依赖混乱）

gdb

```
# 查看当前所有源码搜索路径
show directories

# 查看整个项目所有函数（快速找函数打断点，大项目神器）
info functions
# 模糊查找函数，例如查找所有uart相关函数
info functions uart

# 查看某个文件里的所有函数
info functions src/uart.c::

# 查看头文件宏定义（调试宏依赖问题）
macro expand 宏名
```

---

# 总结最佳实践

1. **长期断点**：写进项目专属 `debug.gdb`，用函数名断点，配合 `save breakpoints` 备份；
2. **多文件大项目**：
    
    - 编译全局加 `-g -O0`；
    - GDB 通过 `directory -r ./` 递归添加源码路径；
    - 编写 shell 一键脚本，实现编译 + 调试全自动；
    
3. 进阶：配合 VSCode 的 GDB 图形化调试，底层调用 gdb，上层可视化看代码、打断点，效率最高。