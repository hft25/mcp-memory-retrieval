# MCP Memory Retrieval · Agent 长期记忆与检索排序

一个可在本机运行的 Agent 长期记忆服务。它通过 MCP 工具或 REST API 保存跨会话信息，使用 SQLite 存储内容和嵌入，并支持语义、关键词和多信号检索。个人改进聚焦于 `ranked` 搜索中候选之间的评分一致性。

## ✨ 改进点 (My Contributions)

- **为每次重排固定评分输入**。同一批候选共用求值时间、衰减窗口和归一化权重。时间或配置在候选处理期间变化时，整批仍使用一套参数，同分时维持候选输入顺序。
- **减少热循环内的重复工作**。在 100 候选固定样例中，重排函数读取时钟、读取衰减配置和归一化权重的次数均由 100 降到 1。固定时间和设置下，100 项分数、排序及调试字段与基线一致。
- **增加回归验证**。测试模拟批内时间和配置变化，检查同信号候选同分，并验证三项准备操作各执行一次。

## 快速开始

需要 Python 3.11+ 和 `uv`。在本仓库目录安装 SQLite 与本地嵌入依赖。

```bash
uv sync --frozen --extra sqlite
uv run --no-sync memory server --storage-backend sqlite_vec
```

`memory server` 通过 stdio 提供 MCP 工具，由 MCP 客户端启动。写入一条记忆后，可以调用 `memory_search` 并传入以下参数。

```json
{
  "query": "async Python task queues",
  "mode": "ranked",
  "limit": 5,
  "include_debug": true
}
```

如果要打开本地仪表板，可另用 `uv run --no-sync memory launch --host 127.0.0.1 --storage-backend sqlite_vec`。本地 ONNX 嵌入在首次使用时可能需要下载模型。

## 检索结构

- [MCP 搜索入口](src/mcp_memory_service/server/handlers/memory.py) 将搜索条件交给存储层，再格式化结果。
- [统一存储接口](src/mcp_memory_service/storage/base.py) 分派搜索模式，并在返回前处理标签和时间等筛选条件。
- [`ranked` 重排](src/mcp_memory_service/reasoning/ranked_search.py) 对向量候选综合计算语义相似度、时间衰减、访问频次和质量。`hybrid` 是另一条检索路径，融合 BM25 和向量结果。

## 验证

```bash
uv sync --frozen --extra dev
uv run --no-sync pytest -q tests/reasoning/test_ranked_search.py
```

## 许可与来源

基于 [MCP Memory Service 13.3.0](https://github.com/doobidoo/mcp-memory-service/tree/ebcaf8b940be03247745261419fd2200ca1b0eb1) 的个人改进版。项目采用 [Apache-2.0](LICENSE)，上游版权和第三方致谢见 [NOTICE](NOTICE)。
