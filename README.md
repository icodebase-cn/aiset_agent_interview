# AI Agent 面试实战项目

> 面向小白的、最全最详细的 AI Agent 面试准备资料，企业级实战项目（Python/Java/Go 三版本）。

---

## 目录导航

### 实战项目

| 版本 | 技术栈 | 目标人群 |
|------|--------|----------|
| [Python 版](project-python/README.md) | FastAPI + LangChain + Milvus + Redis | AI/算法岗、Python 后端 |
| [Java 版](project-java/README.md) | Spring Boot 3 + Spring AI + MyBatis Plus + Milvus | Java 后端开发 |
| [Go 版](project-go/README.md) | Gin + 自研框架 + Milvus + Redis | Go 后端、云原生岗 |


---

## 项目架构

```
aiset_agent_interview/
├── README.md                          # 本文件
├── project-python/                    # 企业级 AI Agent 项目 Python 版
├── project-java/                      # 企业级 AI Agent 项目 Java 版
└── project-go/                        # 企业级 AI Agent 项目 Go 版
```

---

## 快速开始

### 运行实战项目

**Python 版（推荐首选）：**

```bash
cd project-python
cp .env.example .env
# 编辑 .env 填入你的 API Key
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Java 版：**

```bash
cd project-java
mvn clean package -DskipTests
java -jar target/agent-platform-1.0.0.jar
```

**Go 版：**

```bash
cd project-go
go build -o agent-server ./cmd/server
./agent-server
```

---

## 技术架构概览

本项目实现了一个企业级智能客服/知识助手 Agent 平台，核心架构：

```
用户请求 → API 网关 → 意图识别 → Agent 编排器
                                    ├── ReAct Agent（思考-行动-观察循环）
                                    ├── 规划 Agent（任务分解与执行）
                                    ├── RAG Agent（知识检索与生成）
                                    └── 反思 Agent（质量校验）

支撑层：
├── 多路检索引擎（向量 + BM25 + 混合检索 + RRF 融合）
├── 记忆系统（短期：Redis 滑窗 + 长期：向量数据库）
├── 工具系统（搜索、计算器、数据库查询 + MCP）
├── 模型路由（多模型候选 + 三态熔断器 + 自动降级）
├── 全链路追踪（每步操作的 Trace 记录）
└── 文档 ETL（PDF/Word 解析 → 分块 → 向量化 → 入库）
```

---

## 贡献指南

欢迎提交 Issue 和 Pull Request！

- 发现面试题有误或需要补充？请提 Issue
- 有新的面试经验想分享？欢迎 PR
- 项目代码有 Bug？请提 Issue 并附上复现步骤

---

## 许可证

本项目采用 [MIT License](LICENSE) 开源。
