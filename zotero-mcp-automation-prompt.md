# Zotero MCP Server 自动化安装 Prompt

> 用途：将该 Prompt 复制给 AI，使其自动完成 Zotero MCP Server 的安装、WorkBuddy MCP 配置以及可复用 skill 的沉淀。

---

## 一、约束项与踩坑总结

| # | 问题 | 根因 | 解决方案 |
|---|---|---|---|
| 1 | `uvx zotero-mcp` 在 WorkBuddy 沙箱里跑不起来 | `uvx` 默认要写 `~/.local/share/uv/tools`，被沙箱拦截 | 改用 `uv pip install` 装到 workspace 的 `.venv`，并把 `UV_CACHE_DIR` 指到 workspace 内 |
| 2 | PyPI 上存在两个极易混淆的包 | `zotero-mcp`（kujenga）只搜元数据；`zotero-mcp-server`（54yyyu）才支持全文/笔记/批注/集合/标签 | 明确安装 `zotero-mcp-server` |
| 3 | 两个包的 CLI 入口不一样 | kujenga 是 `zotero-mcp` 裸命令；54yyyu 是 `zotero-mcp serve` | `mcp.json` 里的 `args` 要写 `["serve"]` |
| 4 | MCP stdio 传输协议细节 | 当前 MCP Python SDK 1.28.0 用的是换行分隔 JSON，不是传统 `Content-Length` 帧 | 不影响配置，但手动调试时要注意 |
| 5 | WorkBuddy 不会自动启用新 MCP | 安全机制要求用户手动信任 | 必须在连接器管理页点“信任” |
| 6 | Zotero 本地 API 有前置条件 | 需要 Zotero 桌面端运行，且开启本地通信开关 | 执行前检查并提示用户 |
| 7 | 元数据搜索可能漏掉内容 | `zotero_search_items` 默认只匹配标题/作者/年份/标签 | 需结合 `zotero_search_notes` 或依赖包的全文回退能力 |

---

## 二、可直接复制使用的自动化 Prompt

````markdown
请帮我在当前 WorkBuddy workspace 中完成以下自动化任务：

【目标】
1. 安装并配置 Zotero MCP Server，使 Kimi/WorkBuddy 能通过本地 Zotero API 与 Zotero 桌面端交互。
2. 将本次安装配置流程沉淀为一个可复用的 WorkBuddy skill，方便以后一键复用。

【核心要求】
- 不要写死任何绝对路径。所有路径必须在运行时动态检测。
- 如果环境缺失，必须自动安装或创建，不能报错后停止。
- 每完成一步都要汇报检测结果和实际使用的路径。

【必须遵守的约束】
1. 不要直接使用 `uvx` 运行 MCP server，因为 WorkBuddy 沙箱会拦截 `~/.local/share/uv` 写入。
2. 安装包名必须是 `zotero-mcp-server`（维护者 54yyyu），不要安装 `zotero-mcp`。
3. `mcp.json` 里的 `command` 必须指向 workspace `.venv/bin/zotero-mcp`，`args` 必须是 `["serve"]`。
4. `mcp.json` 里的环境变量只设置 `"ZOTERO_LOCAL": "true"`，本地 API 不需要 API Key。
5. MCP Python SDK 当前使用换行分隔的 JSON 进行 stdio 通信；只要服务器能正常响应 `initialize` 请求即可，不要纠结 Content-Length 帧。

【动态路径发现规则】
- **workspace 路径**：使用当前工作目录 `pwd`，或从环境变量 / 文件上下文推断。下文用 `<workspace>` 表示检测到的路径。
- **uv 路径**：先执行 `which uv` 或 `command -v uv`。如果找不到，自动通过官方脚本安装 uv（`curl -LsSf https://astral.sh/uv/install.sh | sh`），安装完成后重新检测。
- **Python 解释器**：优先使用 WorkBuddy 托管 Python（`/Users/$USER/.workbuddy/binaries/python/versions/*/bin/python3` 中版本最高者）。如果没有，回退到系统 `python3`。
- **.venv 路径**：`<workspace>/.venv`。如果不存在，用检测到的 Python 或 uv 创建：`uv venv <workspace>/.venv --python <python_path>`。
- **skill-creator 脚本路径**：在 `/Applications/WorkBuddy.app` 中搜索 `init_skill.py`（例如 `find /Applications/WorkBuddy.app -name init_skill.py`）。如果找不到，尝试候选路径：
  - `/Applications/WorkBuddy.app/Contents/Resources/app.asar.unpacked/resources/builtin-skills/skill-creator/scripts/init_skill.py`
  - `/Applications/WorkBuddy.app/Contents/Resources/app.asar/resources/builtin-skills/skill-creator/scripts/init_skill.py`
- **home 目录**：使用 `$HOME` 或 `~`，不要硬编码用户名。

【执行步骤】

步骤 0：环境完整度检查与自动修复
1. 检测并汇报当前 workspace 绝对路径。
2. 检测 `uv`：
   - 若存在，记录其绝对路径。
   - 若不存在，执行官方安装脚本，安装后重新检测；若仍失败，向用户报告并停止。
3. 检测 Python：
   - 优先查找 WorkBuddy 托管 Python，记录最高版本的解释器路径。
   - 若不存在，回退到 `which python3`。
4. 检测 `.venv`：
   - 若不存在，用 uv 创建：
     ```bash
     uv venv <workspace>/.venv --python <python_path>
     ```
   - 若存在但 Python 版本不兼容，提示用户后由用户决定是否重建。
5. 检测 Zotero 本地 API：
   - 访问 `http://127.0.0.1:23119/connector/ping`。
   - 若未返回 "Zotero is running"，提示用户启动 Zotero 并勾选本地 API 开关，然后重试；这一步不能自动修复，必须让用户处理。

步骤 1：安装 zotero-mcp-server
- 使用以下命令安装到 workspace 的 `.venv`：
  ```bash
  UV_CACHE_DIR=<workspace>/.uv-cache \
    <uv_path> pip install zotero-mcp-server \
    --python <workspace>/.venv/bin/python
  ```
- 验证命令入口存在：`<workspace>/.venv/bin/zotero-mcp --help` 应出现 `serve` 子命令。

步骤 2：验证 MCP 服务可启动
- 向 stdin 发送一条标准 MCP `initialize` 请求，确认服务器返回 `serverInfo.name == "Zotero"` 且无致命错误。
- 请求示例（换行分隔 JSON）：
  ```text
  {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}
  ```
- 命令：
  ```bash
  ZOTERO_LOCAL=true <workspace>/.venv/bin/zotero-mcp serve
  ```

步骤 3：写入 WorkBuddy MCP 配置
- 检测 `~/.workbuddy/mcp.json` 是否存在：
  - 若不存在，创建新文件。
  - 若存在，读取并合并，不要覆盖其他 `mcpServers`。
- 写入或更新如下配置：
  ```json
  {
    "mcpServers": {
      "zotero": {
        "command": "<workspace>/.venv/bin/zotero-mcp",
        "args": ["serve"],
        "env": {
          "ZOTERO_LOCAL": "true"
        }
      }
    }
  }
  ```

步骤 4：沉淀为 skill
- 使用检测到的 skill-creator 脚本初始化 skill：
  ```bash
  <skill_creator_init_script> zotero-mcp-setup --path ~/.workbuddy/skills
  ```
- 编辑生成的 `SKILL.md`，记录：
  - 何时使用此 skill
  - 前置条件（Zotero 运行、本地 API 开启）
  - 安装命令（含 `UV_CACHE_DIR` 处理）
  - `mcp.json` 配置模板
  - 手动信任连接器的步骤
  - 常见排查（Zotero 未运行、本地 API 未勾选、路径错误）
- 删除 `scripts/`、`references/`、`assets/` 下的示例文件。
- 运行对应的 `package_skill.py` 验证并打包。

步骤 5：收尾与提示
- 告知用户：新 MCP 不会自动生效，需打开 WorkBuddy 连接器管理页面，找到 `zotero` 自定义连接器并点击“信任”。
- 提供一个测试话术：“搜一下我 Zotero 里关于流程再造的论文。”

【输出要求】
- 每完成一个步骤，简要汇报状态、检测到的实际路径和使用的命令。
- 最终给出 `~/.workbuddy/mcp.json` 的实际内容。
- 给出 skill 的本地路径。
- 明确列出还需要用户手动执行的 1 步（信任连接器）。
````

---

## 三、当前已生效配置（参考）

本 workspace 实际写入的 `~/.workbuddy/mcp.json`：

```json
{
  "mcpServers": {
    "zotero": {
      "command": "/Volumes/extern-1T-hardisk/workspace/01-repo/playground/zotero-mcp-connection/.venv/bin/zotero-mcp",
      "args": ["serve"],
      "env": {
        "ZOTERO_LOCAL": "true"
      }
    }
  }
}
```

> 注意：配置完成后，仍需在 WorkBuddy 连接器管理页面对 `zotero` 点击 **信任** 才能启用。
