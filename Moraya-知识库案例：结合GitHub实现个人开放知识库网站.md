> Moraya 知识库案例补充说明：图片详解 + 操作引导

---

### 图片 1：Moraya 主编辑界面 + AI 助手实时协作示例

<img alt="image" src="https://github.com/user-attachments/assets/a2714017-de44-4843-bab0-fba9c75f17c3" />

**操作引导**：  
1. 打开 Moraya，创建或打开任意 `.md` 文件。  
2. 在右侧 AI 面板输入你的需求（可引用外部链接）。  
3. AI 会自动调用工具实时补全内容、读取文件、生成结构。  
4. 完成后可直接在编辑区继续手动调整，实现「AI 辅助 + 手动精修」的混合写作流程。

---

### 图片 2：一键发布 - 选择发布目标弹窗

<img alt="7" src="https://github.com/user-attachments/assets/f11a5ee5-9aa2-42f0-a3c4-ae4abf156330" />

**操作引导**：  
1. 在知识库根目录预先配置好 GitHub 发布目标（设置 → Publishing → 添加仓库 + Token）。  
2. 文章编辑完成后，点击右上角 **Publish** 按钮（或快捷键）。  
3. 在此弹窗中勾选目标仓库，点击 **Publish** 即可推送。

---

### 图片 3：发布过程中 - 实时进度提示

<img alt="8" src="https://github.com/user-attachments/assets/1b39faa2-6e52-4e47-8d8a-0c5eb8ee6959" />

**操作引导**：  
- 发布开始后此窗口自动出现，无需额外操作。  
- 等待几秒即可完成（取决于网络与文件大小）。  
- 完成后自动关闭，文章已同步到 GitHub 仓库对应路径。

---

### 图片 4：AI 根据 MORAYA.md 规则文件自动标准化内容

<img alt="9" src="https://github.com/user-attachments/assets/0600fd6d-9582-4b20-903c-66553b2b3ce0" />

**操作引导**：  
1. 在知识库根目录创建 `MORAYA.md` 文件，写入你的写作规范。  
2. 编辑文章时，点击 AI 面板「根据规则补全」或直接发布时自动触发。  
3. AI 会自动修正 Front Matter、插入 TOC、统一格式，极大降低手动维护成本。

---

### 图片 5：最终自动部署后的公开知识库网站效果

<img alt="10" src="https://github.com/user-attachments/assets/4a5a46de-7a39-4dae-88d1-567ea03e5182" />

**操作引导**：  
1. 将 `.md` 文件通过 Moraya Publish 到 GitHub 仓库。  
2. 在仓库中配置 GitHub Actions（或 Vercel / Cloudflare / GitHub Pages 等）。  
3. 每次 Push 后自动触发构建，网站实时更新。  
4. 至此完成「本地写作 → AI 标准化 → 一键 GitHub → 自动上线」的全闭环。

---

**总结**：  
Moraya 从「AI 辅助写作」到「规则标准化」再到「一键发布 + 自动部署」的全部核心流程。  
直接按图片顺序操作，即可在几分钟内搭建起完全私有、可自动发布的个人开放知识库。

