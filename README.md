<h1 align="center">ZHF · Java 后端 / AI 应用</h1>

<p align="center">2027 届 · 求职方向：Java 后端开发（高并发 / 中间件 / AI 应用）</p>

<p align="center">下面两个项目都带完整 README（架构图、时序图、设计取舍、已知限制）和 <code>docs/interview-notes.md</code>（30 秒 / 2 分钟 / 追问三层叙述），压测与评测数据均为本机真实跑出。</p>

> 🔗 **在线项目演示：<https://heushfkse.github.io>**（架构、真实接口输出、压测与评测数据）

---

### 1. [seckill-ticket-system](https://github.com/heushfkse/seckill-ticket-system) — 高并发票务秒杀交易系统

`Spring Boot 3` `MySQL 8` `Redis Lua` `Redis Stream` `Micrometer`

- 核心链路：滑动窗口限流 → 用户维度幂等 SETNX → **Redis Lua 原子预扣**（查重 + 判库存 + 扣减 + 占位）→ 请求流水 → **Stream 异步落单**（手动 ACK / 重试 3 次进 DLQ / XCLAIM 认领）→ DB CAS 扣库存 + 唯一键兜底 → 订单状态机 CAS 支付与关单 → **超时补偿 + 库存对账**
- 实测（单机 12 核 16G，200 并发 × 20000 请求）：**QPS 1593、服务端 P95 32ms / P99 143ms、超卖 0**，Redis 与 DB 库存一致
- 一次真实优化：售罄请求不落库 + 库存 key 预热移出热点路径 → **QPS 889 → 1593、客户端 P95 415ms → 207ms**
- 6 个集成测试直连真实 MySQL / Redis（不 mock）：200 线程抢 100 库存只出 100 单；同用户 20 并发只出 1 单

### 2. [ai-review-rag-platform](https://github.com/heushfkse/ai-review-rag-platform) — 企业级研发知识库 + 智能代码审查

`Spring Boot 3` `RAG` `Ollama` `MySQL` `Redis` `SSE`

- 两阶段后端：文档 ETL（清洗 → 代码感知分块 600/80 → embedding）+ **向量与关键词 RRF 混合检索** → 敏感信息脱敏 → 模型生成 → 输出带**规范引用（citation）**的结构化审查意见
- 工程边界：幂等键、显式状态机、线程池背压、Future 超时取消、超时补偿任务、JSON 解析重试、**规则降级**（模型不可用也给出可解释结论）、脱敏、SSE 推送
- 端到端 **3.76s**（本地 1.5B 模型）；28 个测试全绿；12 条离线评测 hitRate@3 = 1.0（演示语料仅 3 篇，指标饱和，只证明链路正确）

---

### 技术栈

Java 17/21 · Spring Boot 3 · Spring Cloud Alibaba（Nacos / Sentinel / Gateway / OpenFeign）· Dubbo · MyBatis-Plus · MySQL · Redis · RocketMQ · RabbitMQ · JMeter · Arthas

### 联系

GitHub: [@heushfkse](https://github.com/heushfkse)