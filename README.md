# 张典 (Zhangdian)

上海科技大学信息科学与技术学院（电子科学与技术专业）研一在读（2026 级），本科毕业于上海大学微电子学院。研究方向为 AI 芯片微架构、稀疏矩阵加速器设计与 SpinalHDL/Chisel RTL 验证。

- 个人主页：<https://solirg.github.io/>
- 联系邮箱：`zhangdian2026@shanghaitech.edu.cn`

### 竞赛与荣誉

- 2024.12：第七届全国大学生嵌入式芯片与系统设计竞赛（FPGA 创新设计赛道）**全国二等奖**（`SOC-03012431339`）
- 2024.07：第八届全国大学生集成电路创新创业大赛（Robei 杯）**华东赛区二等奖**（`HJCICC202407001240`）
- 2025.07：第九届全国大学生集成电路创新创业大赛（竞业达杯：RISC-V CPU 设计）**华东分赛区三等奖**（`IITCHJCICC25001762`）
- 2026.05：2026 届**上海市普通高等学校优秀毕业生**（`NO.2026102802176`）
- 2025.12：2024–2025 学年**上海市奖学金**（`SJ2025102800059`）

证书扫描件可在主页查看：<https://solirg.github.io/#honors>

### 代码仓库（[`SolirG.github.io`](https://github.com/SolirG/SolirG.github.io)）

- `projects/spada-bf16-accelerator/`：独立复现未开源硬件 RTL 的 *Spada*（ASPLOS '23）稀疏矩阵乘法加速器核心单元（MPE/APE，BF16 数据通路），含 SpinalHDL 源码、13 份 Verilog、Verilator 测试台及 45nm DC 综合脚本。
- `projects/spada-fp64-reference/`：未开源的 *Spada* 硬件全系统顶层（`SpadaTop`、`GlobalCache`、`SwizzleCrossbar`、`TaskManager` 等）SpinalHDL 复现代码与稀疏测试算例。
- `projects/spinalhdl-labs/`：SpinalHDL 硬件描述与仿真测试代码。
