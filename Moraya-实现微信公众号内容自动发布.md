# Moraya 用户 MCP 使用案例：AI规则 + 图片生成 + MCP 实现微信公众号全托管内容生产与发布

**专业级 AI 内容托管实战指南**  
通过 Moraya 的自定义 AI 规则（知识库文件）+ 内置图片生成能力 + MCP 服务器集成，你可以实现**从内容规划 → 一致性图片生成 → Markdown 排版 → 自动发布**的全链路 AI 托管。整个流程只需一句话指令，AI 就能产出“有人味”、人物/场景高度一致的专业公众号内容。

微信公众号 MCP 服务有很多，这里以**文颜 MCP**为例（可随意替换为其他 MCP 服务）。  
文颜 MCP Server 能让 AI 自动将 Markdown 文章排版后一键发布至微信公众号。  
**文颜 MCP 项目地址**：https://github.com/caol64/wenyan-mcp

**核心痛点解决**：  
1. **有人味**：严格规则杜绝“一眼 AI”痕迹。  
2. **一致性**：通过“Body Lock 身材参数锁定 + 面部特征锁定 + 场景/镜头系统”，同一角色在多张图片中保持完美一致。

下面结合 **9 张真实操作截图**，完整一步步教你操作流程（图片已直接嵌入，每张都对应具体步骤）。

## 步骤 1：将文颜 MCP 添加到 Moraya（配置发布能力）
在 Moraya 的 AI 助手聊天界面，直接输入指令：  
“我需要将 @wenyan-md/mcp 这个 MCP 配置到 Moraya https://github.com/caol64/wenyan-mcp”

AI 自动读取文档、安装并连接成功（发现 4 个工具）。

![步骤 1：添加文颜 MCP 成功界面](https://github.com/user-attachments/assets/2ec57369-77d3-4343-b00b-627e151613a6)

## 步骤 2：查看 MCP 可用功能 & 配置真实凭证
AI 继续输出详细说明，提醒替换 `WECHAT_APP_ID` 和 `WECHAT_APP_SECRET`，并把 Moraya 机器 IP 加入微信公众号白名单。

![步骤 2：MCP 功能列表和配置说明](https://github.com/user-attachments/assets/92a512c5-7cf8-49fd-af79-8c82b127ead9)

## 步骤 3：设置面板确认 MCP 连接状态（第 1 屏）
打开 Moraya 设置 → MCP 面板，可见“文颜公众号助手”已显示 **Connected**。

![步骤 3：MCP 设置面板（Connected）](https://github.com/user-attachments/assets/16a6b9c9-9b30-424b-b890-d6a139cb0c30)

## 步骤 4：设置面板确认 MCP 连接状态（第 2 屏）
继续查看详细配置项和 npx 启动命令，所有工具均正常运行。

![步骤 4：MCP 设置面板详细配置](https://github.com/user-attachments/assets/88812062-2245-46ac-a5d9-4889dfb9d621)

## 步骤 5：建立“Body Lock”身材一致性规则（图片生成核心）
在 `MORAYA.md` 规则文件中，专门建立身材参数表格，AI 生成图片时强制遵守，确保同一角色 100% 一致。

![步骤 5：Body Lock 身材参数锁定表格](https://github.com/user-attachments/assets/00b68d48-110f-4e3f-a34b-4d61cfe9b5cb)

## 步骤 6：编写完整公众号运营规则文件（有人味 + 一致性总纲）
`MORAYA.md` 主文件标题《微信公众号 AI 美女图片内容运营规则》，包含 11 大模块（定位、人设、穿搭系统、Prompt 工程、质量检查清单等）。

![步骤 6：完整规则文件主界面](https://github.com/user-attachments/assets/54e41814-102b-49bd-bc61-8b69e14c03f2)

## 步骤 7-9：规则生效后的一键生成与发布（实战效果）
完成规则配置后，你只需对 AI 说：  
“生成一篇《周末下午茶时光》文章，包含 3 张苏念不同场景照片，用文颜 MCP 发布”

AI 自动调用图片生成 → 写出有人味文案 → 排版 → 调用文颜 MCP 一键发布到微信公众号草稿箱。

以下是真实生成发布流程的 3 张效果截图：

![步骤 7：生成文章的 Prompt 与图片生成过程](https://github.com/user-attachments/assets/749f81ed-a9e3-4a5f-827e-383e3550dc81)

![步骤 8：Markdown 自动排版 + 调用发布工具](https://github.com/user-attachments/assets/ad55d468-2e17-42d2-b0eb-a19a4be86bd6)

![步骤 9：文颜 MCP 发布成功，文章已进入微信公众号草稿箱](https://github.com/user-attachments/assets/fa00b739-266e-4ba7-be0c-041ce3360200)

## 完整流程优势总结
- **零代码**：全部通过自然语言指令完成  
- **高一致性**：Body Lock + 规则文件锁定角色、场景、风格  
- **有人味**：质量检查清单 + 红线规则杜绝 AI 痕迹  
- **全托管**：内容生成 → 排版 → 发布 一条龙  
- **可扩展**：随时修改 `MORAYA.md` 即可迭代

**推荐立即尝试**：  
1. 安装最新版 Moraya  
2. 按上面 1-4 步配置文颜 MCP  
3. 复制第 5-6 步的规则模板创建 `MORAYA.md`  
4. 开始你的 AI 公众号托管之旅！

有任何规则调整或新 MCP 集成需求，随时告诉我～  
（本文所有截图均为真实操作界面，已 100% 按原顺序嵌入）