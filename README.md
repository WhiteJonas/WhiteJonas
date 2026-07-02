# 你好，我是徐凯威 👋

北航研究生，方向是 **大语言模型推理系统与请求调度**。关注 LLM/Agent serving 的性能优化——TTFT / TPOT / Goodput 与 SLO 的权衡、基于输出长度预测的调度、Agent 场景下的多轮工具调用优化。喜欢从零把系统亲手实现一遍来吃透原理，从操作系统内核、流水线 CPU 到 LLM 推理引擎。

---

### 🚀 LLM 推理与系统优化

| 项目 | 简介 |
| --- | --- |
| [**nano-vllm**](https://github.com/WhiteJonas/nano-vllm) | 从零复现精简版 LLM 推理引擎：PagedAttention 分页 KV 管理、Prefix Caching 前缀复用、连续批调度与抢占，单卡跑通 Qwen3-0.6B |
| [**paper-reading-notes**](https://github.com/WhiteJonas/paper-reading-notes) | LLM/Agent 推理优化方向的论文精读笔记与讲解：注意力算子、推测解码、推理调度、Agent serving、评测基准 |
| [**sci-ml-benchmark-platform**](https://github.com/WhiteJonas/sci-ml-benchmark-platform) | AI for Science 全栈评测平台：JAX/PyTorch 实现 PINN/DGM/ML-CFD 求解器 + 毫秒级 GPU 性能剖析 + Django 在线评测 |

### 🖥️ 计算机底层系统

| 项目 | 简介 |
| --- | --- |
| [**nanokern**](https://github.com/WhiteJonas/nanokern) | 从零构建的 MIPS R3000 微内核 OS：两级页表与软件 TLB、进程调度、IPC、写时复制 fork、用户态文件系统与 Shell，约 11K 行 C/汇编 |
| [**mips-pipeline-cpu**](https://github.com/WhiteJonas/mips-pipeline-cpu) | Verilog 实现的五级流水线 MIPS CPU：数据前递 + 流水线暂停，AT 定时模型 |
| [**compiler-sysy**](https://github.com/WhiteJonas/compiler-sysy) | Java 从零实现的 SysY(C 子集)→MIPS 编译器：词法/语法分析、错误处理、代码生成与中间代码优化 |

### 🌐 Web 与全栈

| 项目 | 简介 |
| --- | --- |
| [**hospital-management-backend**](https://github.com/WhiteJonas/hospital-management-backend) | 医院信息管理系统后端：Django REST Framework + MySQL，12 实体 3NF 数据库设计 |
| [**wordsgame-backend**](https://github.com/WhiteJonas/wordsgame-backend) | 游戏化背单词 Web 应用的 Django 后端 |

---

### 🛠️ 技术栈

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Verilog](https://img.shields.io/badge/-Verilog-1B1F24?style=flat-square&logo=verilog&logoColor=white)
![Django](https://img.shields.io/badge/-Django-092E20?style=flat-square&logo=django&logoColor=white)
![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

关键词：vLLM · LLM Serving · 请求调度 · PagedAttention · 操作系统 · 计算机组成 · 编译原理
