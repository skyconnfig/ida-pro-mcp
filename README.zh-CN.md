# IDA Pro MCP 中文使用文档

`ida-pro-mcp` 是一个用于 **IDA Pro + MCP（Model Context Protocol）** 的服务器插件组合，方便你把大语言模型（LLM）接入 IDA 做逆向分析。

## 1. 功能概览

通过 `ida-pro-mcp`，你可以在 MCP 客户端中直接调用 IDA 能力，例如：

- 查看函数、全局变量、导入导出符号
- 反编译指定函数
- 获取交叉引用（xrefs）
- 读取类型、结构体、段信息等只读资源
- 在无头模式（`idalib`）下进行自动化分析

---

## 2. 环境要求

在安装前请确认：

1. **Python 3.11+**
2. **IDA Pro 8.3+（推荐 9.x）**
   - 不支持 IDA Free
3. 一个支持 MCP 的客户端（如 Claude/Codex/Cursor/VS Code 等）

---

## 3. 安装步骤

### 3.1 安装 Python 包

```bash
pip uninstall ida-pro-mcp
pip install https://github.com/mrexodia/ida-pro-mcp/archive/refs/heads/main.zip
```

### 3.2 安装并配置插件

```bash
ida-pro-mcp --install
```

> ⚠️ 重要：安装完成后请**完全重启 IDA 和 MCP 客户端**，否则插件和配置可能不会生效。

> 提示：只有在 IDA 中加载了一个二进制文件后，插件菜单才会显示。

---

## 4. 快速开始（推荐流程）

1. 打开 IDA，加载目标二进制文件。
2. 启动并连接你的 MCP 客户端。
3. 在客户端中让模型调用 `ida-pro-mcp` 提供的工具。
4. 从“查看函数列表 → 反编译关键函数 → 添加注释/重命名”开始逐步分析。

一个可直接使用的提示词模板：

```md
你的任务是在 IDA Pro 中分析一个样本。请遵循以下流程：

- 优先查看反编译结果并记录结论
- 重命名函数名和变量名，使语义清晰
- 必要时修正参数和局部变量类型（尤其指针/数组）
- 如果反编译信息不足，再查看汇编并补充注释
- 需要进制转换时必须调用 int_convert，不要手算
- 最后输出一份分析报告（步骤 + 结论）
```

---

## 5. 常用 MCP 资源（Resources）

这些资源是只读状态，便于模型快速理解 IDB：

- `ida://idb/metadata`：IDB 元信息（路径、架构、基址、哈希等）
- `ida://idb/segments`：段信息与权限
- `ida://idb/entrypoints`：入口点信息
- `ida://cursor`：当前光标位置
- `ida://selection`：当前选区范围
- `ida://types`：本地类型列表
- `ida://structs`：结构体/联合体列表

---

## 6. 常用工具（Tools）

建议优先掌握以下工具：

- `lookup_funcs(queries)`：按地址或名称查询函数
- `list_funcs(queries)`：分页列出函数
- `list_globals(queries)`：分页列出全局变量
- `imports(offset, count)`：查看导入符号
- `decompile(addr)`：反编译函数
- `disasm(addr)`：查看反汇编详情
- `xrefs_to(addrs)`：查询对目标地址的交叉引用
- `callees(addrs)`：查询函数调用关系
- `int_convert(inputs)`：数字/字节/ASCII/进制转换

---

## 7. SSE 与无头模式（可选）

### 7.1 启动 SSE 服务

```bash
uv run ida-pro-mcp --transport http://127.0.0.1:8744/sse
```

### 7.2 使用 idalib 无头分析

先安装 `idalib`，然后运行：

```bash
uv run idalib-mcp --host 127.0.0.1 --port 8745 path/to/executable
```

如果是多 Agent 并发，建议加上隔离上下文参数：

```bash
uv run idalib-mcp --isolated-contexts --host 127.0.0.1 --port 8745 path/to/executable
```

这样可避免不同客户端相互切换会话导致上下文串线。

---

## 8. 最佳实践

1. **先去混淆再让模型分析**：字符串加密、控制流平坦化会显著降低分析质量。
2. **优先修复类型信息**：类型正确后，反编译可读性会明显提升。
3. **避免让模型“脑补”**：要求它用工具取证，不要直接下结论。
4. **所有进制转换都走工具**：减少数学幻觉和算错概率。
5. **分阶段输出**：每分析 1~2 个关键函数就总结一次，便于审计。

---

## 9. 常见问题

### Q1：安装后看不到插件菜单？

- 确认 IDA 已加载二进制
- 确认已完整重启 IDA 和客户端
- 重新执行 `ida-pro-mcp --install`

### Q2：模型分析结果不稳定？

- 增加约束：只允许基于工具返回结果得出结论
- 明确步骤：先函数识别、再类型修正、再行为分析
- 对关键结论要求“证据地址 + 调用链”

### Q3：多客户端并行时互相影响？

- 改用 `idalib-mcp --isolated-contexts`
- 用 `idalib_open` / `idalib_switch` 做显式绑定

---

## 10. 参考

- 项目主页：<https://github.com/mrexodia/ida-pro-mcp>
- MCP 协议：<https://modelcontextprotocol.io/introduction>
- IDA Pro：<https://hex-rays.com/ida-pro>
