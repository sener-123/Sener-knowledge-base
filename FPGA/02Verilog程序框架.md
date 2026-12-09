> Verilog 的基本设计单元是**模块（module）** 一个模块由两部分组成：

1. **接口描述**：端口（输入 / 输出）
2. **逻辑功能描述**：内部电路逻辑

### 示例代码

```verilog
module block(a,b,c,d);   //模块名block，端口列表(a,b,c,d)
    input a,b;           //IO说明：输入端口
    output c,d;          //IO说明：输出端口

    assign c = a | b;    //逻辑：或门
    assign d = a & b;    //逻辑：与门

endmodule
```

### Verilog 程序 4 大组成部分

1. **端口定义**：`module 模块名(端口列表);`
2. **IO 说明**：`input / output / inout`，定义每个端口方向
3. **内部信号声明**：`wire / reg / parameter`，模块内部用到的信号
4. **功能定义**：`assign`、`always`等，描述硬件逻辑

# flow_led 流水灯示例 & Verilog 三种功能描述方式

## 示例代码要点

```Verilog
module flow_led(
    input               sys_clk,      //系统时钟
    input               sys_rst_n,    //系统复位，低电平有效
    output reg [3:0]    led           //4个LED灯，输出为reg类型
);

//内部寄存器定义
reg [23:0] counter;

//计数器：计时0.2秒
always @(posedge sys_clk or negedge sys_rst_n) begin
    if (!sys_rst_n)
        counter <= 24'd0;
    else if (counter < 24'd1000_0000)
        counter <= counter + 1'b1;
    else
        counter <= 24'd0;
end

//移位寄存器控制LED，循环移位
always @(posedge sys_clk or negedge sys_rst_n) begin
    if (!sys_rst_n)
        led <= 4'b0001;
    else if(counter == 24'd1000_0000)
        led[3:0] <= {led[2:0],led[3]}; //拼接运算符循环左移
    else
        led <= led;
end

endmodule
```

> 关键点：`output reg [3:0] led`：输出端口直接定义为 reg，可在 always 块内赋值。
![[Pasted image 20260829084003.png]]
## 功能定义 3 种写法（**互相并行**）

1. **assign 语句** 专门描述**组合逻辑**，驱动 wire 类型信号。
2. **always 语句** 可以写**时序逻辑 / 组合逻辑**，块内部`begin‑end`之间是顺序执行； ⚠️ **多个 always 块之间是并行执行**。
3. **例化实例元件** 直接调用门电路 / 其他模块，例：`and #2 u1(q,a,b);`

### 重要区别

- `always`块**内部**：`begin‑end`里面语句顺序执行。
- 模块中多个`always`、assign、实例化之间：**全部并行，不分先后**。

### 时序逻辑敏感列表

`@(posedge sys_clk or negedge sys_rst_n)`

- `posedge sys_clk`：时钟上升沿触发
- `negedge sys_rst_n`：复位低电平有效，异步复位

### 拼接运算符在这里的应用

`led[3:0] <= {led[2:0],led[3]};` 把低 3 位`led[2:0]`和最高位`led[3]`拼接，实现循环移位，流水灯效果。

### 计数器

`reg [23:0] counter;` 24 位寄存器做计时，计数到阈值后触发 LED 移位。

---

### 易考笔记总结

1. `output reg`：输出端口是 reg 类型，允许 always 块赋值；普通`output`默认是 wire，只能 assign 驱动。
2. 异步复位：敏感列表同时写时钟上升沿 + 复位下降沿。
3. 并行 vs 顺序：**always 块之间并行；一个 always 内部 begin‑end 顺序**。
4. `{}`拼接运算符实现循环移位。
# Verilog 模块调用（模块实例化）

> 模块调用：信号通过端口在模块之间传递。 `parameter`参数可以在实例化时重写，极大提升模块复用灵活性。

### 右侧被调用子模块 `time_count`

```Verilog
module time_count(
    input        clk,
    input        rst_n,
    output reg   flag
);
parameter MAX_NUM = 50000_000;  //参数，可被外部改写
reg [24:0] cnt;
//内部计数逻辑省略
endmodule
```

### 顶层模块 `seg_led_static_top`，实例化调用子模块

```Verilog
module seg_led_static_top (
    input               sys_clk,
    input               sys_rst_n,
    output [5:0]        sel,
    output [7:0]        seg_led
);

parameter TIME_SHOW = 25'd25000_000; //0.5s对应的计数值
wire add_flag; //连接子模块输出的内部连线（wire）

//========模块实例化，重写parameter参数========
time_count #(
    .MAX_NUM(TIME_SHOW)  //把子模块MAX_NUM，改写为顶层的TIME_SHOW
) u_time_count(
	.clk(sys_clk),
    .rst_n(sys_rst_n),
    .flag(add_flag)
);

endmodule
```

## 实例化语法拆解

```
子模块名 #( .参数名(传入值) ) 实例化名( .子模块端口(顶层信号) );
```

1. `time_count`：**被调用的子模块名字**
2. `#( .MAX_NUM(TIME_SHOW) )`：**参数重写**，修改子模块内部`parameter`，不用改动子模块源码
3. `u_time_count`：实例化名，自己随便起，代表这一个硬件实例
4. `.clk(sys_clk)`：端口映射
    - `.clk`：子模块的端口
    - `sys_clk`：顶层模块的信号，连接到子模块端口

> 💡端口映射两种写法： ① **命名关联：`.子模块端口(顶层信号)`，顺序无关。 ② 位置关联：直接按端口顺序写信号，可读性差，容易出错。
![[Pasted image 20260829084149.png]]
### 关键考点

1. 模块调用时，**子模块输出要连到顶层的`wire`信号**，不能用 reg。
2. `#( )` 用来修改`parameter`参数，实现同一个子模块适配不同计数阈值，复用性强。
3. 实例化语句属于并行语句，写在模块内部，always/assign 外面。
4. 一个子模块可以多次实例化，生成多个硬件副本。

`<=`：**非阻塞赋值**，Verilog 时序逻辑（`always @(posedge clk)`时序块）专用赋值符号。

## 核心区分：`<=`非阻塞赋值 vs `=`阻塞赋值

### 1. `<=` 非阻塞赋值（时序逻辑，写在时钟沿 always 块）

```
counter <= counter + 1'b1;
```

- **不是小于等于比较运算符！** 这里是赋值符号。
- 执行逻辑：**先计算右边全部表达式的值，时钟沿到来之后，统一把结果更新给左边寄存器**。
- 块内多条`<=`语句**同时更新**，不会互相干扰，专门用来模拟寄存器硬件。

> 对应硬件：触发器，时钟上升沿，所有寄存器同时刷新。

|项目|模块 (module)|实例化|
|---|---|---|
|本质|电路模板 / 图纸|按照模板生成真实硬件|
|语法|`module 名字(); ... endmodule`|`模块名 实例名(端口连接);`|
|硬件|只定义，不占用资源|消耗 FPGA / 芯片硬件资源|
|数量|写 1 次|可以实例化 N 次，生成 N 份硬件|
|parameter|模块内写默认参数|实例化`#()`可以改写参数|
