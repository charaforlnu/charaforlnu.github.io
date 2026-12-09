---
layout: post
title: "基于 Zynq-7020 的 INT8 矩阵计算加速器设计"
date: 2026-12-09 18:00:00 +0800
categories: [FPGA, Project]
tags: [Zynq-7020, INT8, Matrix Accelerator, AXI, ARM]
---





# 一. 系统架构

## 1.架构图

```
![简略架构图](/assets/image/zynq7020-int8-matrix-accelerator/架构图(简略).png)
```

## 2.设计目标 

**核心计算目标**：实现固定规模的 INT8 矩阵乘法，完成 \(4\times16\) 与 \(16\times4\) 矩阵相乘，输出 \(4\times4\) 的 INT32 结果。

**硬件加速目标**：采用 16 PE 并行点积架构，将原本串行执行的 16 个点积任务映射到多个计算单元并行执行，以增加硬件资源消耗为代价降低计算延迟。

**系统集成目标**：基于 Zynq-7020 的 PS/PL 异构架构，通过 AXI4-Lite 实现 ARM 处理器对矩阵计算 IP 的控制，完成数据输入、计算启动和结果读取，并通过 UART 实现上位机交互与结果验证。



## 3.一次运算的流程

1. **PC / 上位机：测试数据生成**

   Python 生成输入矩阵，通过 UART 将测试数据发送至 Zynq-7020，同时在本地计算参考结果。

2. **PS：数据接收与计算控制**

   ARM Cortex-A9 接收串口数据，通过 AXI4-Lite 向 PL 侧计算 IP 写入输入矩阵、配置计算参数并启动计算。

3. **PL：矩阵计算**

   FPGA 逻辑接收输入数据，通过内部调度逻辑组织多个 PE 并行执行点积运算，完成矩阵乘法。

4. **PS：计算结果读取**

   PL 将计算结果保存至结果寄存器，PS 通过 AXI4-Lite 读取计算完成状态及运算结果。

5. **PC：结果接收与验证**

   PS 通过 UART 回传计算结果，PC 接收数据并与软件参考结果比较，验证硬件计算正确性。



## **4. 系统模块划分**

### 4.1 模块总览

​      **(pc侧)**

​                 Python 上位机:负责数据生成、串口通信、结果校验`art_matrix_latency.py`

​                 UART配置:

| 参数     | 配置              |
| -------- | ----------------- |
| 波特率   | 115200 baud       |
| 数据位   | 8 bit             |
| 校验位   | None              |
| 停止位   | 1 bit             |
| 通信方式 | UART 异步串行通信 |

​      **(ps侧)**

​                ARM 裸机程序:负责数据接收、寄存器访问、计算控制`helloworld.c`

​      **(连接层)**

​               AXI4-Lite Slave:处理 PS 对自定义 IP 的读写请求 `matrix_axi_slave_lite_v1_0_S00_AXI.v`

​               **Data Width**:32bit

​               **Address Width**:5bit

​               **Base Address**:0x43C00000



​     **(pl侧)**

​              Matrix Engine Top:组织矩阵计算引擎 `matrix_engine_top.sv`

​              PE Scheduler:计算任务调度与控制   `matrix_pe_scheduler.sv`

​              PE / 点积计算单元:执行 INT8 点积运算 `dot_product_core.v`

​               结果寄存逻辑:保存并提供 INT32 计算结果 `matrix_engine_top.sv`

### 4.2 数据流向

```
![数据流向架构图](/assets/image/zynq7020-int8-matrix-accelerator/架构图(数据流向).png)
```



## 5.结果分析

### 5.1Resource Utilization

| 硬件资源 | 已使用 | 总资源  | 利用率 |
| -------- | ------ | ------- | ------ |
| LUT      | 8,125  | 53,200  | 15.27% |
| FF       | 12,862 | 106,400 | 12.09% |
| Slice    | 3,602  | 13,300  | 27.08% |
| BRAM     | 0      | 140     | 0%     |
| DSP      | 0      | 220     | 0%     |
| BUFG     | 1      | 32      | 3.13%  |

这里编译器没有使用BRAM和DSP,猜测原因

1.运算位宽比较小,而且没有显示制定DSP映射

2.矩阵规模小,且并行访问 且BRAM访问端口有限





### 5.2 STA

| 指标              | 实验结果  | 含义                 |
| ----------------- | --------- | -------------------- |
| Clock Frequency   | 50 MHz    | PL 工作时钟          |
| Clock Period      | 20 ns     | 时钟周期             |
| WNS               | +3.138 ns | 全局最差最大延迟裕量 |
| TNS               | 0 ns      | 最大延迟总负裕量     |
| WHS               | +0.043 ns | 最差保持时间裕量     |
| THS               | 0 ns      | 保持时间总负裕量     |
| Timing Violations | 0         | 无时序违规           |

 关键路径分析:

普通Setup路径

| 指标               | 数值      |
| ------------------ | --------- |
| Data Path Delay    | 11.687 ns |
| Logic Delay        | 0.484 ns  |
| Routing Delay      | 11.203 ns |
| Routing Delay 占比 | 95.86%    |
| Logic Levels       | 1         |
| Setup Slack        | +7.528 ns |

这里面 组合逻辑计算其实没有占据很多延迟 而是 ROUTING DALAY占据了大量延迟 

异步复位路径(关键路径)

| 指标               | 数值      |
| ------------------ | --------- |
| Data Path Delay    | 16.132 ns |
| Routing Delay      | 15.575 ns |
| Routing Delay 占比 | 96.55%    |
| Recovery Slack     | +3.138 ns |

同理 ROUTING DALAY占据了大量延迟  主要原因是高删除 某一段复位网络扇出达到了6,353 不过没有导致什么时序违规 所以目前不作为优化方向



### 5.3Power

| 功耗指标            | 估算值  |
| ------------------- | ------- |
| Total On-Chip Power | 1.386 W |
| Dynamic Power       | 1.256 W |
| Static Power        | 0.130 W |
| PS7 Power           | 1.175 W |
| PL Clocks           | 0.014 W |
| PL Slice Logic      | 0.030 W |
| PL Signals          | 0.037 W |
| Confidence Level    | Medium  |



### 5.4并行计算性能分析

| 指标           | 串行计算   | 并行计算  |
| -------------- | ---------- | --------- |
| 计算周期数     | 337 cycles | 18 cycles |
| 相对周期加速比 | 1×         | 18.72×    |
| 随机测试       | 100组通过  | 100组通过 |
| 特殊输入测试   | 4组通过    | 4组通过   |



### 5.5系统性能瓶颈

| 指标                      | 平均耗时             |
| ------------------------- | -------------------- |
| PC 端到端延迟             | 27.299 ms            |
| PC 串口写入及 Flush       | 8.493 ms             |
| Flush 后等待响应          | 18.806 ms            |
| ARM 控制及 AXI 访问总过程 | 128 μs               |
| 输入矩阵写入阶段          | 113 μs               |
| 状态轮询阶段              | 0 μs（整数计时结果） |
| 结果读取阶段              | 13 μs                |







# 6.性能瓶颈和优化设想

1.目前没有显示指定映射DSP+BRAM  如果未来计算量和数据量增加 可考虑优化

2.目前端到端瓶颈为 UART通信和相关软件处理 考虑

​    2.1.提高波特率

​    2.2.优化数据协议

​    2.3.更换通信接口

3.在 PS-PL 交互阶段的逐元素数据搬运是主要性能开销。考虑引入DMA数据搬运

