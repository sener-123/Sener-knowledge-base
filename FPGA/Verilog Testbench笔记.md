
## Testbench 简介
testbench文件其实就是通过模拟输入信号的变化来观察输出信号的波形是否符合设计要求。

### `timescale 时间单位/时间精度
`timescale 1ns/1ns
- 第一个1ns：时间单位为1ns
- 第二个1ns：时间精度为1ns
> 注意：时间单位不能比时间精度还小。
> 时间单位：运行一次仿真所用的时间
> 时间精度：仿真显示的最小刻度

### 延时 #
`#10`：延时10个单位时间
例：`timescale 1ns/1ns`下，`#10` 表示延时10ns

## 仿真信号定义，激励用reg， 输出观测用wire

### initial
对信号进行初始化，**只会执行一次**。

### 随机函数 $random
- `{$random}%x`：随机取 `[0, x‑1]` 之间的数字，x为正整数
- `$random%x`：随机取 `[-(x‑1), x‑1]` 的数字

### 系统任务
- `$display`：打印信息，自动换行
- `$stop`：暂停仿真
- `$readmemb`：读取文件函数
- `$monitor`：持续监测变量；变量发生变化就打印对应信息

### 信号定义习惯
- 输入信号：一般用`reg`定义，方便always块生成模拟激励
- 输出信号：一般直接用`wire`引出

### 时钟生成示例
```verilog
always#10 sys_clk = ~sys_clk;
````


## Modelsim TCL常用命令
| 命令                             | 说明                                      |
| ------------------------------ | --------------------------------------- |
| `vlib work`                    | 创建work库目录                               |
| `vmap work work`               | 逻辑库work映射到物理路径work                      |
| `vlog -work work ./src/test.v` | 编译verilog文件到work库                       |
| `vsim 顶层模块名`                   | 启动仿真                                    |
| `add wave *`                   | 添加所有信号到波形；`add wave -divider "名称"`添加分割线 |
| `view wave`                    | 打开波形窗口                                  |
| `view structure`               | 打开结构窗口                                  |
| `view signals`                 | 打开信号窗口                                  |
| `restart`                      | 复位仿真时间，清空仿真数据；修改代码后restart无效，要重新编译      |
| `run 1ms`                      | 运行指定仿真时间，支持ns/us/ms/s单位                 |
| `run -all`                     | 一直运行直到$stop/$finish                     |
| `quit -sim`                    | 退出仿真，不关闭软件                              |
| `quit`                         | 完全退出Modelsim                            |
modelsim中Ctrl+H消掉前缀，Ctrl+G进行分组