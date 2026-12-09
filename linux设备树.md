`mux_reg conf_reg input_reg mux_mode input_val`
这是**设备树 DTS 里常用的多路选择器
## 各个参数逐个定义

```
mux_reg conf_reg input_reg mux_mode input_val
```

1. **mux_reg** 多路选择器控制寄存器物理地址（基地址偏移），用来选择输入通道。
2. **conf_reg** 引脚配置寄存器 **地址** ，一般控制驱动能力、上下拉、电气属性。
3. **input_reg** 多路选择器的输入状态寄存器，用来读取外部输入电平（GPIO 输入模式下采样电平）。
4. **mux_mode** 要写入 `mux_reg` 的数值；写入这个值，代表把多路选择器切到对应的通道。
5. **input_val** 保留 / 掩码参数。

SoC 内部有模拟多路开关： 一个外部引脚可以路由到**不同内部模块**（GPIO、UART、SPI、LCD、I2S 等）。 这个宏一次性配置三件事：

1. 往 `mux_reg` 写入 `mux_mode` → **切换引脚功能（复用功能选择）**
2. 使用 `conf_reg` → 配置引脚电气参数（上下拉、速率、驱动）
3. 使用 `input_reg` → 引脚作为输入时，读取电平的寄存器
4. mux_mode写入值写到 mux_reg，选择引脚外部功能（GPIO/I2S/MIC）
5. input_val写入值写到 input_reg，选择片内通路（通道选择）


