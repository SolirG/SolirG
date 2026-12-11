# 张典 (Zhangdian)

上海科技大学信息科学与技术学院（电子科学与技术专业）硕士一年级在读（2026 级），本科毕业于上海大学微电子学院。研究方向为 AI 芯片微架构、稀疏矩阵加速器设计与 SpinalHDL/Chisel RTL 验证。

- 个人主页：<https://solirg.github.io/>
- 联系邮箱：`zhangdian2026@shanghaitech.edu.cn`

### 竞赛与荣誉

- 2024.12：第七届全国大学生嵌入式芯片与系统设计竞赛（FPGA 创新设计赛道）**全国二等奖**（`SOC-03012431339`）
- 2024.07：第八届全国大学生集成电路创新创业大赛（Robei 杯）**华东赛区二等奖**（`HJCICC202407001240`）
- 2025.07：第九届全国大学生集成电路创新创业大赛（竞业达杯：RISC-V CPU 设计）**华东分赛区三等奖**（`IITCHJCICC25001762`）
- 2026.05：2026 届**上海市普通高等学校优秀毕业生**（`NO.2026102802176`）
- 2025.12：2024–2025 学年**上海市奖学金**（`SJ2025102800059`）

证书扫描件可在主页查看：<https://solirg.github.io/#honors>

### 开源硬件仓库

ASPLOS '23 论文 *Spada* 官方仅公开了软件模拟器，未开源硬件 RTL。以下两个仓库为基于最新全系统 Wave 8 架构的独立硬件复现与变体实现：

- [`SolirG/spada-fp64-rtl`](https://github.com/SolirG/spada-fp64-rtl)：**SPADA FP64 全系统硬件 RTL（Wave 8）**——使用 SpinalHDL 实现包含 `SpadaTop`、`GlobalCache`（1.5 MiB / 4-MSHR）、`SwizzleCrossbar` 与 `BandPartitioner`/`WindowAdapter` 的完整架构。7 个 SuiteSparse 矩阵 Verilator 全数验证通过，1 GHz 下几何平均 **10.49 GFLOPS**（达原论文 Fig.10 的 **116.1%**）；28nm 1 GHz 综合全部 20 个模块时序收敛，芯片总面积 `18.24 mm²`、功耗 `3.01 W`。
- [`SolirG/spada-bf16-rtl`](https://github.com/SolirG/spada-bf16-rtl)：**SPADA BF16 稀疏矩阵加速器 RTL（Wave 8）**——将算术单元替换为 3 级流水 BF16 浮点通路，并采用 Compact-32b 压缩编码降低 HBM 带宽需求。7 矩阵实测全部零误差通过，几何平均 **13.92 GFLOPS**（达原论文 FP64 的 **154.0%**），附带高速 C++ Verilator 驱动与自动校验脚本。
