# FastMCP 学习笔记：工具检索与多工具程序化编排

- 学习日期：2026-12-18
- 项目地址：[PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp)
- 学习方式：官方文档与公开实现调研；本文示例用于说明机制，未进行本地性能对照实验。

## 1. 为什么研究 FastMCP

在前面学习 IBM ContextForge 时，我意识到，MCP Gateway 最基本的职责是聚合、管理和转发工具。但当工具数量不断增多时，仅通过权限过滤和业务分组并不能彻底解决模型选择工具的问题。

相比通用网关的管理功能，我更关心两个方面：

1. **如何从大量工具中准确找到当前任务需要的工具？**
2. **如何高效组合多个工具，减少不必要的模型推理？**

FastMCP 的 Tool Search 和 Code Mode 正好对应这两个问题。前者解决工具的按需发现，后者解决多工具的程序化执行。两者都可以在原有业务工具之上使用，而不必改变每个工具的具体实现。

注：本文讨论的是独立的 FastMCP 框架，并非 MCP Python SDK 中同名的内置 FastMCP 类。Tool Search 和 Code Mode 在 FastMCP 3.1.0 中引入；本文根据学习时的官方文档整理，具体 API 应以安装版本为准。

## 2. Tool Search：将工具搜索本身封装为 MCP Tool

### 2.1 从全量工具暴露到按需发现

传统 MCP 客户端通常通过 `tools/list` 获取可见的工具定义，再将这些定义交给 LLM。工具越多，模型需要阅读的描述和参数 Schema 就越多，可能造成上下文开销和选择干扰。

FastMCP 提供 Search Transform，对原有工具目录进行转换。启用后，默认向客户端暴露两个元工具：

- `search_tools`：根据搜索请求返回相关工具及其定义。
- `call_tool`：根据工具名称和参数将请求转发至实际业务工具。

需要直接暴露的常用工具也可以通过配置保留。原有工具并没有被删除，而是改变了发现方式。

```mermaid
flowchart TD
    A[用户问题] --> B[LLM 理解意图并构造检索请求]
    B --> C[search_tools]
    C --> D[检索候选工具]
    D --> E[返回候选工具及 Schema]
    E --> F[LLM 选择工具并填写参数]
    F --> G[call_tool]
    G --> H[实际业务工具]
    H --> I[返回结果]
```

例如，用户想查询某张运单的运输状态。LLM 首先构造与运输轨迹相关的查询，调用工具检索接口；服务端从可见目录中召回若干候选工具，LLM 再决定调用哪个工具，并填入运单编号。

我认为这个设计最巧妙的地方是：**将工具发现也作为一种工具调用来实现**。客户端仍然通过标准 MCP 接口交互，无须为了搜索工具新增一套独立通信协议。

### 2.2 智能检索不一定需要 LLM

我最初的疑问是：既然工具选择需要理解用户意图，那么 `search_tools` 本身是否一定要内置大模型？

实际上，Agent 已经负责理解任务并构造搜索请求。工具检索只需要根据查询找到可能相关的工具，完全可以由传统检索算法完成。

| 方案 | 核心思路 | 是否需要生成式 LLM |
| --- | --- | --- |
| Regex | 根据工具相关文本做正则匹配 | 否 |
| BM25 | 基于词项统计进行相关性排序 | 否 |
| Embedding | 通过查询与工具文本的向量相似度召回 | 否，需要向量模型 |
| Reranker | 对召回候选进行相关性精排 | 不一定，需要排序模型或其他排序算法 |
| LLM 判断 | 联合阅读查询及工具描述，判断工具适用性 | 是 |
| 混合检索 | 结合关键词与语义检索等多种信号 | 取决于组合方案 |

FastMCP 提供 Regex 和 BM25 搜索策略，官方文档还介绍了实验性的 Jev 模型排序方案。Embedding、Reranker 等是值得参考的通用扩展方向，并非本文已验证的 FastMCP 原生检索实现。

例如，使用 BM25 只需要为 Server 增加一个 Transform：

```python
from fastmcp import FastMCP
from fastmcp.server.transforms.search import BM25SearchTransform

mcp = FastMCP(
    "Tool Server",
    transforms=[BM25SearchTransform(max_results=5)]
)
```

原有工具定义保持不变。

### 2.3 我的理解：工具选择是一种检索问题

这与传统 RAG 的思想非常相似。RAG 先从知识库召回相关片段，再由 LLM 根据证据回答问题；Tool Search 则先从工具目录召回候选能力，再由 LLM 进行实际决策。

但两者存在一个关键区别：文档片段主要提供信息，而工具可以执行操作，某个工具的输出还可能决定下一步需要什么工具。因此，检索不能只围绕用户最初的问题进行一次。

此外：

- 权限过滤解决用户**能不能用**某个工具。
- 相关性检索解决当前任务**可能需要哪些**工具。
- LLM 决策解决**实际调用哪个**工具以及如何填写参数。

这三个层次不能混为一谈。隐藏工具不代表禁止访问，工具调用仍然需要独立的权限验证。

**我最关心的是工具召回率。** 如果正确工具在初筛时就已经被遗漏，后续模型即使具备较强的推理能力，也很难完成任务。与其盲目追求更小的 Top-K，我更希望比较不同召回策略在 Recall@K、选择正确率、任务完成率、Token 和响应延迟上的表现。

## 3. 动态索引维护：如何处理工具变更

假设已经为工具目录建立了 BM25 索引，随后新增工具、删除工具或修改工具说明。如果继续使用原有索引，就可能出现召回结果与实际目录不一致的问题。

FastMCP 的 BM25 搜索采用惰性构建与内容 Hash 检测：

1. 第一次搜索时才创建内存索引。
2. 后续检索根据当前可检索文本判断目录内容是否发生变化。
3. 索引不存在或内容发生变化时重建。
4. 目录未变化时继续使用已有索引。

```mermaid
flowchart TD
    A[检索请求] --> B[获取当前候选目录]
    B --> C[计算可检索内容的 Hash]
    C --> D{索引缺失或内容变化}
    D -->|是| E[重新建立索引]
    D -->|否| F[复用内存索引]
    E --> G[BM25 排序]
    F --> G
    G --> H[返回候选工具]
```

Hash 检测并不只是比较工具名称，还需要反映可检索文本的变化。例如工具名称没有改变，但描述由查询订单改为查询订单与配送信息，仍应重新建立相应索引。

### 我的评价

这是一种比较务实的缓存失效设计，与其为了工具目录维护一套复杂的增量索引机制，不如先根据目录规模与更新频率选择简单的按需重建。

当工具数量较少且变动频率不高时，重建索引通常足够。工具规模较大、更新频繁或存在不同权限范围时，则需要进一步考虑构建成本、缓存命中以及不同可见目录之间的隔离。

这个点值得借鉴，但我认为它只是支撑 Tool Search 的工程细节，并非本次学习最重要的技术创新。

## 4. Code Mode：将工具编排从逐步推理转为代码执行

### 4.1 传统多工具调用的问题

在 ReAct 等 Agent 执行模式下，一个工具的结果通常需要先返回 LLM，由模型分析中间结果，再决定下一次调用。

例如，用户希望根据某个订单的收货城市查询当地天气：

```text
LLM 选择查询订单工具
    ↓
订单工具返回结果
    ↓
LLM 从订单结果中提取收货城市
    ↓
天气工具返回结果
    ↓
LLM 整理最终答案
```

这样的方式具备很强的灵活性，但如果后续操作已经能够确定，例如从前一个工具的结果中提取字段，再将该字段作为下一个工具的参数，就未必需要每次都经过模型推理。

### 4.2 Code Mode 的核心机制

Code Mode 默认提供三个元工具：

| 元工具 | 作用 |
| --- | --- |
| `search` | 检索相关工具的名称与简要描述 |
| `get_schema` | 获取指定工具的参数和返回结构 |
| `execute` | 在受限的 Python 沙箱内执行生成的代码 |

LLM 按需发现工具、读取 Schema 后，可以生成一段代码来完成多个调用。

以下为说明机制的假想业务工具示例，返回结构假定为所示字段：

```python
order = await call_tool(
    "query_order",
    {"order_id": "123456"}
)

weather = await call_tool(
    "query_weather",
    {"city": order["city"]}
)

return weather
```

这段代码作为一次 `execute` 工具请求交给沙箱。订单工具的结果直接供天气工具使用，不必先进入 LLM 的上下文。

```mermaid
flowchart TD
    A[LLM 发现工具并读取 Schema] --> B[生成编排代码]
    B --> C[execute]
    subgraph Sandbox[受限代码执行环境]
        C --> D[查询订单]
        D --> E[提取收货城市]
        E --> F[查询天气]
        F --> G[返回所需结果]
    end
    G --> H[LLM 整理回答]
```

在这个例子中，业务工具仍然执行两次。减少的是两次调用之间不必要的模型推理，以及中间结果进入模型上下文的开销。实际节省多少，还需要计入搜索、读取 Schema、代码生成和执行的成本，不能简单根据工具次数推断。

### 4.3 为什么它适合多工具场景？

我认为 Code Mode 比较适合以下几类任务：

- 工具之间存在清晰的输入输出依赖。
- 需要遍历多个对象，批量执行查询。
- 需要对中间结果过滤、排序、统计和整合。
- 能根据已有信息提前确定执行逻辑。

这种方式和 Workflow 有一定相似之处，但通常 Workflow 是开发人员预先定义好的，而 Code Mode 可以由 LLM 针对当前任务临时生成执行流程。

**我将它理解为 LLM 负责规划，代码负责确定性执行。** 不过生成的流程本身仍然可能出错，需要校验和错误处理机制，不能视为正确性保证。

当任务十分开放、必须理解复杂的中间结果才能决定下一步时，ReAct 仍有优势。Code Mode 和 ReAct 可以互补，不必二选一。

### 4.4 沙箱与权限边界

LLM 生成的代码是不可信输入，不能直接使用 Python 的 `exec()` 在服务端运行。

FastMCP 的 Code Mode 默认使用 Monty 沙箱，并支持资源与工具调用次数限制。还可以配置整轮执行超时。沙箱中的工具代理通过正常工具调用链执行，业务工具仍需要自身的权限检查与参数校验。

特别需要注意的是，沙箱限制的是生成的编排代码，而不是自动隔离所有底层业务工具。业务工具本身具有的数据库、文件和网络访问能力依然需要独立管理。

Code Mode 目前属于实验性功能；是否用于生产，应考虑执行安全、工具副作用、异常恢复和实际性能收益。

### 4.5 我的评价

这是本次学习中与 Tool Search 同样值得关注的设计。它并不直接提升工具检索准确率，而是解决选出多个工具以后，如何更高效完成任务的问题。

对于只有一个工具的简单任务，直接调用通常更加高效。对于存在明确依赖关系的多步任务，特别是批量操作和数据处理，程序化编排可能更有价值。

## 5. Proxy / Mount：统一聚合独立 MCP 服务

FastMCP 通过 Proxy 和 Mount 将多个独立服务聚合起来：

- Proxy：将外部 MCP 服务封装为可转发请求的代理。
- Mount：将子服务挂载到父级 Server，使其工具通过统一入口暴露。

例如：

```python
from fastmcp import FastMCP
from fastmcp.server import create_proxy

gateway = FastMCP("Gateway")

gateway.mount(
    create_proxy("http://order-service/mcp"),
    namespace="order"
)

gateway.mount(
    create_proxy("http://transport-service/mcp"),
    namespace="transport"
)
```

以上 URL 为虚构的业务服务示例。使用 namespace 可以区分来源，减少同名工具冲突。外部 MCP Server 继续独立运行，网关负责聚合与调用转发。

```mermaid
flowchart TD
    A[Agent / MCP Client] --> B[FastMCP Gateway]
    B --> C[Tool Search 或 Code Mode]
    C --> D[Mounted Proxy A]
    C --> E[Mounted Proxy B]
    D --> F[订单 MCP Server]
    E --> G[运输 MCP Server]
```

### 我的评价

这个模块在设计思想上与之前学习的 ContextForge 比较类似，本身不是新的工具选择算法。真正有价值的是多个模块可以组合使用：先聚合工具，再执行检索或程序化编排，同时保持权限和执行逻辑的边界。

对于已有稳定网关的场景，不必为了引入 Proxy / Mount 就整体替换架构。更值得关注的是能否复用原有统一接口，并在其之上增加需要的发现或执行能力。

## 6. 总结

| 技术 | 解决的问题 | 我的评价 |
| --- | --- | --- |
| Tool Search | 从大量工具中找到相关候选 | 最值得进一步研究，尤其是召回率和排序策略 |
| 动态索引 | 工具变更后的检索一致性 | 合理且简单的工程实现 |
| Code Mode | 多工具间的数据传递和执行编排 | 值得研究，可能降低多步任务的推理开销 |
| Proxy / Mount | 聚合多个独立服务 | 通用网关能力，不必单独为此重构系统 |

这次学习让我进一步区分了工具管理、发现、决策与编排四个不同层次。

后续最感兴趣的是：怎样在召回准确率与成本之间找到平衡，以及怎样根据任务类型合理选择逐步推理还是程序化执行。工具数量少并不意味着必须引入检索；任务链条较短也不意味着一定要启用 Code Mode。应该先明确实际问题，再选择合适的技术，而不是为了使用新框架而增加复杂度。

## 参考资料

- [FastMCP 官方仓库](https://github.com/PrefectHQ/fastmcp)
- [Tool Search](https://gofastmcp.com/docs/servers/transforms/tool-search)
- [BM25 示例代码](https://github.com/PrefectHQ/fastmcp/blob/main/examples/search/server_bm25.py)
- [Code Mode](https://gofastmcp.com/docs/servers/transforms/code-mode)
- [MCP Proxy Provider](https://gofastmcp.com/docs/servers/providers/proxy)
- [Composing Servers](https://gofastmcp.com/docs/servers/composition)
- [Cloudflare: Code Mode](https://blog.cloudflare.com/code-mode-mcp/)
