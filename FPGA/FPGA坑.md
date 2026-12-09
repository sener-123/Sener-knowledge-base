写更新变量，非阻塞赋值一定注意比较的是哪个值。
例如限幅，要比较下一时刻的值之后再在if和else里面赋值
```verilog
// 这里因为非阻塞赋值如果想要将pwm_ccr限制住需用下一时刻的值作比较
if (pwm_ccr + 32'd10 > PWM_ARR - 1)  // 直接判断目标值
	pwm_ccr <= PWM_ARR;
else
    pwm_ccr <= pwm_ccr + 32'd10;
```
