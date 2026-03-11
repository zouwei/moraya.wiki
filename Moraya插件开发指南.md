**协议**: JSON-RPC 2.0 over stdio

---

## 目录

1. [概述](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E6%A6%82%E8%BF%B0)
2. [快速开始](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)
3. [插件目录结构](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E6%8F%92%E4%BB%B6%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
4. [plugin.json 清单文件](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#pluginjson-%E6%B8%85%E5%8D%95%E6%96%87%E4%BB%B6)
5. [插件入口程序](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E6%8F%92%E4%BB%B6%E5%85%A5%E5%8F%A3%E7%A8%8B%E5%BA%8F)
6. [Moraya Plugin API](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#moraya-plugin-api)
7. [权限系统](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E6%9D%83%E9%99%90%E7%B3%BB%E7%BB%9F)
8. [安装与调试](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E5%AE%89%E8%A3%85%E4%B8%8E%E8%B0%83%E8%AF%95)
9. [完整示例：图片 EXIF 标记插件](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E5%AE%8C%E6%95%B4%E7%A4%BA%E4%BE%8B%E5%9B%BE%E7%89%87-exif-%E6%A0%87%E8%AE%B0%E6%8F%92%E4%BB%B6)
10. [发布到社区市场](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E5%8F%91%E5%B8%83%E5%88%B0%E7%A4%BE%E5%8C%BA%E5%B8%82%E5%9C%BA)
11. [API 参考速查](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#api-%E5%8F%82%E8%80%83%E9%80%9F%E6%9F%A5)

---

## 概述

Moraya 插件系统基于 **JSON-RPC 2.0 over stdio** 协议。每个插件是一个独立的子进程，由 Moraya 的 Rust 后端管理其生命周期。Moraya 通过标准输入（stdin）发送 JSON-RPC 请求，插件通过标准输出（stdout）返回响应。

**设计原则**：

- 插件运行在独立进程中，与 Moraya 主进程完全隔离
- 通过权限声明（`permissions`）精确控制插件的能力边界
- 用户显式触发插件执行（右键菜单），对文档内容有完整的审查控制权

---

## 快速开始

```bash
# 1. 创建插件目录
mkdir my-plugin && cd my-plugin

# 2. 创建清单文件
touch plugin.json

# 3. 编写入口程序（以 Node.js 为例）
touch index.js

# 4. 打包为 zip
zip -r my-plugin.zip plugin.json index.js

# 5. 在 Moraya 中安装
# Settings → Plugins → Install from File → 选择 my-plugin.zip
```

---

## 插件目录结构

```text
my-plugin.zip
├── plugin.json          # 必须：插件清单（位于 zip 根目录）
├── index.js             # 入口程序（macOS/Linux）
├── index.exe            # 入口程序（Windows，可选）
├── icon.png             # 可选：128×128 图标
└── assets/              # 可选：其他资源文件
```

> **重要**：`plugin.json` 必须位于 zip 的根目录，不能在子文件夹内。

---

## plugin.json 清单文件

完整示例：

```json
{
  "id": "com.example.my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "A brief description of what this plugin does.",
  "author": "Your Name <you@example.com>",
  "license": "MIT",
  "apiVersion": "0.1",
  "homepage": "https://github.com/example/my-plugin",
  "protocol": "jsonrpc-stdio",
  "sandboxLevel": "local",
  "entry": {
    "darwin-aarch64": "node index.js",
    "darwin-x86_64": "node index.js",
    "win32": "node index.js",
    "linux-x86_64": "node index.js"
  },
  "permissions": [
    "editor:read",
    "editor:write",
    "net:external"
  ],
  "permissionReasons": {
    "editor:read": "Reads the current document to process its content.",
    "editor:write": "Writes the modified content back to the editor.",
    "net:external": "Downloads images from remote URLs."
  },
  "limits": {
    "ai:chat:callsPerMinute": 10,
    "ai:chat:tokensPerDay": 50000
  }
}
```

### 字段说明

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | ✅ | 全局唯一标识符，推荐反向域名格式 `com.yourname.plugin-name` |
| `name` | string | ✅ | 用户可见的插件名称 |
| `version` | string | ✅ | 语义化版本号，如 `1.0.0` |
| `description` | string | ✅ | 一句话描述插件功能 |
| `author` | string | ✅ | 作者名，可包含邮箱 |
| `license` | string | ✅ | 开源协议，如 `MIT`、`Apache-2.0` |
| `apiVersion` | string | ✅ | 当前固定为 `"0.1"` |
| `protocol` | string | ✅ | 当前固定为 `"jsonrpc-stdio"` |
| `sandboxLevel` | string | ✅ | 沙箱级别，见下方说明 |
| `entry` | object | ✅ | 各平台入口命令，至少提供一个平台 |
| `permissions` | array | ✅ | 权限声明列表，见[权限系统](vscode-webview://1ok0qf665b20sg60utr1ir6o3gguknosbbkongmtbethpgjqtn9b/index.html?id=36fd03f3-ebc7-4660-85da-2ef33948654f&origin=10feeec6-3f26-48d1-bb91-f858baa3895e&swVersion=4&extensionId=Anthropic.claude-code&platform=electron&vscode-resource-base-authority=vscode-resource.vscode-cdn.net&parentOrigin=vscode-file%3A%2F%2Fvscode-app&session=dc44412c-e5c6-4919-8433-a7229e579db9#%E6%9D%83%E9%99%90%E7%B3%BB%E7%BB%9F) |
| `permissionReasons` | object | 推荐 | 向用户解释每个权限的用途 |
| `homepage` | string | — | 插件主页或 GitHub 仓库地址 |
| `limits` | object | — | AI API 调用限额（防止滥用） |

### sandboxLevel

| 值 | 含义 |
| --- | --- |
| `sandbox` | 最严格，仅允许内存操作，不可访问文件系统 |
| `local` | 可读写用户授权的本地目录 |
| `system` | 最高权限，可执行系统命令（安装时需用户明确确认） |

### entry 平台键

| 键 | 平台 |
| --- | --- |
| `darwin-aarch64` | macOS Apple Silicon |
| `darwin-x86_64` | macOS Intel |
| `win32` | Windows x64 |
| `linux-x86_64` | Linux x64 |

`entry` 值是一条 shell 命令，相对于插件解压目录执行。支持任何运行时：

```json
"entry": {
  "darwin-aarch64": "node index.js",
  "darwin-aarch64": "python3 main.py",
  "darwin-aarch64": "./plugin-binary"
}
```

---

## 插件入口程序

插件是一个长驻进程，启动后持续读取 stdin，对每个 JSON-RPC 请求写一行响应到 stdout。

### 通信规范

- 每个 JSON-RPC 消息占 **一行**（以 `\n` 结尾）
- stdout 只写 JSON-RPC 响应，不写其他内容
- stderr 可用于调试日志（Moraya 会忽略 stderr）
- 进程持续运行，直到 Moraya 关闭其 stdin

### Node.js 模板

```javascript
#!/usr/bin/env node
// index.js — Moraya Plugin Entry Point

const readline = require('readline');

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  terminal: false,
});

// 处理每一行 JSON-RPC 请求
rl.on('line', async (line) => {
  let request;
  try {
    request = JSON.parse(line.trim());
  } catch {
    return; // 忽略无效 JSON
  }

  const { id, method, params } = request;

  try {
    const result = await handleMethod(method, params ?? {});
    respond(id, result);
  } catch (err) {
    respondError(id, -32000, err.message ?? String(err));
  }
});

// 路由分发
async function handleMethod(method, params) {
  switch (method) {
    case 'run':
      return await run(params);
    default:
      throw new Error(`Unknown method: ${method}`);
  }
}

// 核心业务逻辑
async function run(params) {
  const { markdown, filePath, kbDir } = params;

  // 处理文档内容
  const modified = markdown.replace('Hello', 'Hi');

  return { markdown: modified };
}

// JSON-RPC 响应工具函数
function respond(id, result) {
  const response = JSON.stringify({ jsonrpc: '2.0', id, result });
  process.stdout.write(response + '\n');
}

function respondError(id, code, message) {
  const response = JSON.stringify({
    jsonrpc: '2.0',
    id,
    error: { code, message },
  });
  process.stdout.write(response + '\n');
}
```

### Python 模板

```python
#!/usr/bin/env python3
# main.py — Moraya Plugin Entry Point

import sys
import json
import asyncio

async def run(params: dict) -> dict:
    markdown = params.get('markdown', '')
    file_path = params.get('filePath')   # str | None
    kb_dir = params.get('kbDir')         # str | None

    # 处理文档内容
    modified = markdown.replace('Hello', 'Hi')

    return {'markdown': modified}

async def handle_method(method: str, params: dict):
    if method == 'run':
        return await run(params)
    else:
        raise ValueError(f'Unknown method: {method}')

def respond(id_, result):
    msg = json.dumps({'jsonrpc': '2.0', 'id': id_, 'result': result})
    sys.stdout.write(msg + '\n')
    sys.stdout.flush()

def respond_error(id_, code: int, message: str):
    msg = json.dumps({'jsonrpc': '2.0', 'id': id_, 'error': {'code': code, 'message': message}})
    sys.stdout.write(msg + '\n')
    sys.stdout.flush()

async def main():
    loop = asyncio.get_event_loop()
    reader = asyncio.StreamReader()
    protocol = asyncio.StreamReaderProtocol(reader)
    await loop.connect_read_pipe(lambda: protocol, sys.stdin)

    while True:
        line = await reader.readline()
        if not line:
            break
        try:
            request = json.loads(line.decode().strip())
        except json.JSONDecodeError:
            continue

        id_ = request.get('id')
        method = request.get('method', '')
        params = request.get('params', {})

        try:
            result = await handle_method(method, params)
            respond(id_, result)
        except Exception as e:
            respond_error(id_, -32000, str(e))

if __name__ == '__main__':
    asyncio.run(main())
```

---

## Moraya Plugin API

### 触发机制（用户如何启动插件）

用户在编辑器正文区域（非表格、非图片）**右键点击**，Moraya 弹出插件菜单，列出所有已启用且正在运行的插件。用户点击插件名称后，Moraya 调用插件的 `run` 方法。

> **仅当插件 processState 为 `running` 时**才会出现在菜单中。插件需要先在 Settings → Plugins 中启用，才会进入 running 状态。

---

### `run` — 主方法（必须实现）

这是 Moraya 调用插件的唯一标准入口。

**请求**（Moraya → 插件）：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "run",
  "params": {
    "markdown": "# Hello\n\nThis is my document.\n\n![img](https://example.com/photo.jpg)\n",
    "filePath": "/Users/alice/Documents/notes/article.md",
    "kbDir": "/Users/alice/Documents/notes"
  }
}
```

**参数说明**：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `markdown` | `string` | 当前文档的完整 Markdown 内容（含 YAML frontmatter） |
| `filePath` | \`string | null\` |
| `kbDir` | \`string | null\` |

**响应**（插件 → Moraya）：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "markdown": "# Hello\n\nThis is my document.\n\n![img](notes/images/photo.jpg)\n"
  }
}
```

**响应字段**：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `markdown` | `string` | 修改后的 Markdown 内容。若与原内容相同，Moraya 不会更新编辑器，并提示"无变更" |

**写回机制**：

- Moraya 收到响应后，若 `result.markdown` 与当前内容不同，自动调用 `syncContent()` 将新内容写入 ProseMirror 编辑器
- 写入操作经过完整的 Markdown 解析管线，支持 frontmatter、表格、代码块等所有 Moraya 原生语法
- 写入后编辑器历史（Undo/Redo）会被重置

**错误响应**：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32000,
    "message": "Failed to download image: connection timeout"
  }
}
```

Moraya 会将 `error.message` 以 toast 形式展示给用户。

---

### `ai:chat` — AI 对话（需权限）

调用 Moraya 当前配置的 AI 模型进行文本对话。

**请求**：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "ai:chat",
  "params": {
    "messages": [
      { "role": "user", "content": "Summarize this text: ..." }
    ],
    "model": "claude-3-5-sonnet-20241022"
  }
}
```

**响应**：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": "This text discusses..."
  }
}
```

> 需要在 `permissions` 中声明 `ai:chat`，并在 `limits` 中设置合理的速率限制。

---

### `ai:image` — AI 图像生成（需权限）

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "ai:image",
  "params": {
    "prompt": "A serene mountain landscape at sunset",
    "size": "1024x1024"
  }
}
```

响应返回图片的本地路径或 base64 数据。

---

### `ai:voice` — 语音转文字（需权限）

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "ai:voice",
  "params": {
    "audioPath": "/tmp/recording.wav"
  }
}
```

---

## 权限系统

所有权限在 `plugin.json` 的 `permissions` 数组中声明。安装时 Moraya 向用户展示权限列表，用户确认后方可安装。

| 权限 | 说明 |
| --- | --- |
| `editor:read` | 读取当前编辑器的 Markdown 内容及文件路径 |
| `editor:write` | 将修改后的 Markdown 内容写回编辑器 |
| `ai:chat` | 调用 Moraya 配置的 AI 模型进行文本对话 |
| `ai:image` | 调用 AI 图像生成 |
| `ai:voice` | 调用语音转文字 |
| `ai:voice:capture` | 访问麦克风进行实时录音 |
| `net:external` | 访问外部网络（HTTP/HTTPS 请求） |

**最小权限原则**：只声明插件实际需要的权限。每个权限应配套 `permissionReasons` 向用户说明原因。

---

## 安装与调试

### 本地开发安装

```bash
# 打包插件
cd my-plugin
zip -r my-plugin.zip plugin.json index.js

# 在 Moraya 中安装
# Settings → Plugins → Install from File
```

### 调试技巧

**1. 使用 stderr 输出日志**

```javascript
// 安全：stderr 不会污染 JSON-RPC 通信
process.stderr.write(`[DEBUG] params: ${JSON.stringify(params)}\n`);
```

```python
import sys
print(f'[DEBUG] markdown length: {len(markdown)}', file=sys.stderr)
```

**2. 模拟 Moraya 的调用**

在终端手动测试插件：

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"run","params":{"markdown":"# Hello\n","filePath":null,"kbDir":null}}' | node index.js
```

**3. 检查插件进程状态**

在 Moraya 的 Settings → Plugins 界面，每个插件显示其 processState：

- `running` — 运行正常，可在右键菜单中触发
- `starting` — 启动中
- `error` — 启动失败（检查 entry 命令是否正确）
- `stopped` — 已禁用

---

## 完整示例：图片 EXIF 标记插件

这是一个完整的实际插件示例，实现以下流程：

1. 从 Markdown 中提取远程图片 URL
2. 下载图片到知识库的 `images/` 目录
3. 为图片写入 EXIF 信息（作者、来源 URL）
4. 将文档中的远程 URL 替换为本地路径

### plugin.json

```json
{
  "id": "com.example.image-exif-tagger",
  "name": "Image EXIF Tagger",
  "version": "1.0.0",
  "description": "Downloads remote images to your knowledge base and tags them with EXIF metadata.",
  "author": "Example Author",
  "license": "MIT",
  "apiVersion": "0.1",
  "protocol": "jsonrpc-stdio",
  "sandboxLevel": "local",
  "entry": {
    "darwin-aarch64": "node index.js",
    "darwin-x86_64": "node index.js",
    "win32": "node index.js",
    "linux-x86_64": "node index.js"
  },
  "permissions": [
    "editor:read",
    "editor:write",
    "net:external"
  ],
  "permissionReasons": {
    "editor:read": "Reads the document to find remote image URLs.",
    "editor:write": "Replaces remote URLs with local paths after download.",
    "net:external": "Downloads images from remote servers."
  }
}
```

### index.js

```javascript
#!/usr/bin/env node
'use strict';

const readline = require('readline');
const fs = require('fs');
const path = require('path');
const https = require('https');
const http = require('http');
const { execFileSync } = require('child_process');

// ── JSON-RPC 通信层 ──────────────────────────────────────────

const rl = readline.createInterface({ input: process.stdin, terminal: false });

rl.on('line', async (line) => {
  let req;
  try { req = JSON.parse(line.trim()); } catch { return; }

  const { id, method, params = {} } = req;
  try {
    const result = await dispatch(method, params);
    write(id, result);
  } catch (e) {
    writeError(id, -32000, e.message ?? String(e));
  }
});

function write(id, result) {
  process.stdout.write(JSON.stringify({ jsonrpc: '2.0', id, result }) + '\n');
}

function writeError(id, code, message) {
  process.stdout.write(JSON.stringify({ jsonrpc: '2.0', id, error: { code, message } }) + '\n');
}

// ── 方法路由 ─────────────────────────────────────────────────

async function dispatch(method, params) {
  if (method === 'run') return await run(params);
  throw new Error(`Unknown method: ${method}`);
}

// ── 核心逻辑 ─────────────────────────────────────────────────

async function run({ markdown, filePath, kbDir }) {
  // Gap 3: 确定保存目录
  // 优先使用知识库目录，其次使用文档同级目录，都没有则报错
  let saveDir;
  if (kbDir) {
    saveDir = path.join(kbDir, 'images');
  } else if (filePath) {
    saveDir = path.join(path.dirname(filePath), 'images');
  } else {
    throw new Error('No knowledge base or file path available. Please save the document first or set a knowledge base.');
  }

  // 确保目录存在
  fs.mkdirSync(saveDir, { recursive: true });

  // Gap 1: 提取 markdown 中的远程图片 URL
  const remoteUrlRegex = /!\[([^\]]*)\]\((https?:\/\/[^)]+)\)/g;
  const matches = [...markdown.matchAll(remoteUrlRegex)];

  if (matches.length === 0) {
    return { markdown }; // 无变更
  }

  // 下载并替换
  let updated = markdown;
  for (const match of matches) {
    const [fullMatch, altText, url] = match;

    try {
      // 下载图片
      const filename = sanitizeFilename(url);
      const localPath = path.join(saveDir, filename);

      if (!fs.existsSync(localPath)) {
        await downloadFile(url, localPath);
        // 写入 EXIF 信息（需要系统安装 exiftool）
        writeExif(localPath, {
          author: 'Moraya',
          source: url,
          comment: `Downloaded by Image EXIF Tagger plugin on ${new Date().toISOString()}`,
        });
      }

      // 计算相对路径（相对于文档文件）
      const docDir = filePath ? path.dirname(filePath) : kbDir;
      const relativePath = path.relative(docDir, localPath).replace(/\\/g, '/');
      const newMd = `![${altText}](${relativePath})`;
      updated = updated.replace(fullMatch, newMd);

    } catch (e) {
      process.stderr.write(`[WARN] Failed to process ${url}: ${e.message}\n`);
      // 跳过失败的图片，继续处理其他图片
    }
  }

  // Gap 2: 返回修改后的 markdown
  return { markdown: updated };
}

// ── 工具函数 ─────────────────────────────────────────────────

function sanitizeFilename(url) {
  const parsed = new URL(url);
  // 取 URL 路径最后一段作为文件名
  const basename = path.basename(parsed.pathname) || 'image';
  // 仅保留安全字符
  const safe = basename.replace(/[^a-zA-Z0-9._-]/g, '_');
  // 避免重名：加入 URL hash 前 6 位
  const hash = Buffer.from(url).toString('base64').slice(0, 6).replace(/[/+=]/g, '_');
  const ext = path.extname(safe) || '.jpg';
  const stem = path.basename(safe, ext);
  return `${stem}_${hash}${ext}`;
}

function downloadFile(url, destPath) {
  return new Promise((resolve, reject) => {
    const proto = url.startsWith('https') ? https : http;
    const file = fs.createWriteStream(destPath);
    proto.get(url, (res) => {
      if (res.statusCode !== 200) {
        file.close();
        fs.unlinkSync(destPath);
        return reject(new Error(`HTTP ${res.statusCode} for ${url}`));
      }
      res.pipe(file);
      file.on('finish', () => { file.close(); resolve(); });
    }).on('error', (e) => {
      file.close();
      if (fs.existsSync(destPath)) fs.unlinkSync(destPath);
      reject(e);
    });
  });
}

function writeExif(filePath, { author, source, comment }) {
  try {
    // 需要系统安装 exiftool: https://exiftool.org/
    execFileSync('exiftool', [
      `-Author=${author}`,
      `-Source=${source}`,
      `-Comment=${comment}`,
      '-overwrite_original',
      filePath,
    ], { timeout: 10000 });
  } catch {
    // exiftool 未安装时跳过（不影响下载和替换功能）
    process.stderr.write('[INFO] exiftool not found, skipping EXIF write\n');
  }
}
```

### 使用方式

1. 打包并安装插件
2. 在 Settings → Plugins 中启用插件（等待 processState 变为 `running`）
3. 打开包含远程图片 URL 的 Markdown 文档
4. 在编辑器正文区域**右键点击**
5. 在弹出菜单中点击 **"Image EXIF Tagger"**
6. 插件自动下载图片、写入 EXIF、替换 URL，编辑器内容实时更新

---

## 发布到社区市场

### 仓库结构要求

```text
your-github-repo/
├── plugin.json            # 清单文件（在仓库根目录）
├── icon.png               # 128×128 插件图标
├── README.md              # 插件说明文档
└── releases/
    └── v1.0.0/
        ├── plugin-darwin-aarch64.zip
        ├── plugin-darwin-x86_64.zip
        ├── plugin-win32.zip
        └── plugin-linux-x86_64.zip
```

### 提交到注册表

向 [moraya-plugin-registry](https://github.com/moraya-app/moraya-plugin-registry) 提交 Pull Request，在 `index.json` 中添加一条：

```json
{
  "id": "com.example.my-plugin",
  "repo": "example/my-plugin",
  "category": "productivity",
  "verified": false,
  "pinnedVersion": "1.0.0",
  "sha256": {
    "darwin-aarch64": "abc123...",
    "darwin-x86_64": "def456...",
    "win32": "ghi789...",
    "linux-x86_64": "jkl012..."
  }
}
```

**sha256** 是对应平台 zip 包的 SHA-256 校验值，用于安装时完整性验证：

```bash
shasum -a 256 plugin-darwin-aarch64.zip
```

---

## API 参考速查

### JSON-RPC 请求格式

```text
{ "jsonrpc": "2.0", "id": <number>, "method": "<string>", "params": <object> }
```

### JSON-RPC 响应格式

```text
{ "jsonrpc": "2.0", "id": <number>, "result": <any> }
{ "jsonrpc": "2.0", "id": <number>, "error": { "code": <number>, "message": "<string>" } }
```

### `run` 方法完整签名

```typescript
// 请求参数
interface RunParams {
  markdown: string;       // 当前文档完整 Markdown（含 frontmatter）
  filePath: string | null; // 文档绝对路径，新文档为 null
  kbDir: string | null;    // 激活的知识库目录路径，未设置为 null
}

// 响应结果
interface RunResult {
  markdown: string; // 修改后的 Markdown，与输入相同则 Moraya 显示"无变更"
}
```

### 写回规则

| 条件 | Moraya 行为 |
| --- | --- |
| `result.markdown` 与原内容不同 | 调用 `syncContent()` 更新编辑器，提示"Plugin applied" |
| `result.markdown` 与原内容相同 | 不更新编辑器，提示"No changes" |
| 插件返回 `error` | 以 toast 形式显示 `error.message`，不修改编辑器 |
| 插件响应超时或崩溃 | 显示错误提示，不修改编辑器 |

### 错误码约定

| 错误码 | 含义 |
| --- | --- |
| `-32700` | JSON 解析错误 |
| `-32601` | 未知方法 |
| `-32000` | 应用层错误（网络、文件 IO、权限等） |

---

*Moraya Plugin Developer Guide — 随版本更新，最新版本请参见官方文档。*