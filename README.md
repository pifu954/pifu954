## 你好，我是 pifu954 👋

C++ 工程师，目前在做工业软件（CAD 二次开发、大体积 C++ 工程的编译调试与性能定位）。
业余时间在往 **高性能系统 / AI Infra** 方向走：从内存分配器开始，往推理引擎去。

### 正在做

**[ConcurrentMemoryPool](https://github.com/pifu954/Cplusplus/tree/master/Project/ConcurrentMemoryPool)** —— 高并发内存分配器

- 三层缓存（线程私有 / 中心 / 页）+ span 页级管理 + 三级基数树页号映射
- 单线程比 CRT `malloc` 快 **8×**，16 线程快 **18×**，常驻内存只有一半
- 修过一个 x64 上必现的越界写：单层页表只覆盖 4GB，而 `VirtualAlloc` 返回的地址在 TB 级
- 带基准数据、回归测试，以及一份写清"哪里还没做好"的[缺陷清单](https://github.com/pifu954/Cplusplus/blob/master/Project/ConcurrentMemoryPool/DESIGN.md)
- 机器：Win11 / 16 逻辑核 / MSVC 19.43.34809
- 构建：Ninja + RelWithDebInfo（cmake -DMP_UTF8_SOURCES=ON）
- 命令：build\bench.exe 50000 3    日期：2026-12-03

### 接下来

读 llama.cpp，从零实现一个 mini 推理引擎：GGUF 解析 → KV cache → sampling → batch 调度。

### 在学

C++ 内存模型与无锁数据结构 · perf / 火焰图 · LLM 推理的显存调度

### 找我

📫 pifu954@users.noreply.github.com
