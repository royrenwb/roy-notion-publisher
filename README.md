# Notion Publisher

一键从 Notion 发布内容到微信公众号的工具。

## 📦 关于

Notion Publisher 是发布流程中的最后执行器，专门用于将 Notion 页面或本地 Markdown 文件直接发布到微信公众号。

## ✨ 功能特性

- **灵活的输入方式**：支持从 Notion Page ID 或本地 Markdown 文件发布
- **智能图片处理**：
  - 自动检测 Notion 页面中的图片数量
  - 智能建议是否需要添加 AI 插图
  - 保留所有现有图片的原始格式
  - 自动下载远程图片、上传本地图片并替换为微信公众号链接
- **微信公众号优化**：应用干净、可读性良好的 CSS 样式
- **摘要支持**：支持自定义文章摘要

## 📋 依赖关系

这个工具是完整发布工作流的一部分。为了完成完整的 ABCD 流程（获取 → 配图 → 封面 → 发布），你可能还需要以下技能：

| 技能 | 用途 | 链接 |
|-------|---------|------|
| **baoyu-article-illustrator** | 智能文章配图，支持 20+ 种风格 | [待添加] |
| **baoyu-cover-image** | 封面图生成，5D 定制系统 | [待添加] |

**注意**：Notion Publisher 可以独立使用于 A 和 D 步骤，但 B 和 C 步骤需要上述技能。

## 🚀 快速开始

### 1. 安装

```bash
cd notion-publisher
npm install
```

### 2. 配置

创建配置文件 `~/.config/notion-publisher/config.json`：

```json
{
  "notion_key": "ntn_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "wechat_appid": "wxXXXXXXXXXXXXXX",
  "wechat_secret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "author": "你的名字"
}
```

**获取配置信息**：

- **Notion Key**：登录 Notion → 设置和成员 → 我的连接 → 开发者集成 → 新建集成 → 复制 Internal Integration Token
- **WeChat AppID & Secret**：登录微信公众平台 → 开发 → 基本配置 → 开发者ID（AppID）和开发者密码（AppSecret）

### 3. 使用方法

#### 从本地文件发布（推荐）

```bash
node bin/publish.js ./draft.md cover.png --digest "摘要"
```

#### 从 Notion 页面 ID 发布

```bash
node bin/publish.js <PAGE_ID> cover.png --digest "摘要"
```

## 📖 工作流程（ABCD）

发布高质量文章，请按照以下顺序执行：

### 📊 图片数量检查（智能决策点）

执行 A 步骤时，自动判断是否需要进入 B 步骤：

| 图片数量 | 建议 | 操作 |
|---------|------|------|
| **0-2 张** | ⚠️ 不足 | 执行 B（添加 2-4 张插图） |
| **3-5 张** | 🔶 中等 | 询问用户："添加更多插图？（是/否）" |
| **6-10 张** | 🟡 平衡 | 询问用户："使用 AI 插图增强？（是/否）" |
| **11+ 张** | ✅ 充足 | 跳过 B，进入 C（仅生成封面） |

**重要**：
- 总是向用户报告图片数量："文章包含 X 张图片"
- 图片数量为 3-10 时，等待用户确认
- 图片数量 >10 时，自动跳过 B 步骤并通知用户

### A - 获取（拉取）

获取内容。
- 如果从 Notion：通过 Notion API 获取，**保留所有现有图片**
- 使用 `jq` 或 API 辅助工具将 Notion blocks 转换为 Markdown
- **关键**：自动检测并统计页面中的所有图片
- 导出到：`notion-publish-workspace/draft.md`
- **向用户报告**："文章包含 X 张图片"
- **目标**：获得一个可编辑的本地 `draft.md` 文件，保留所有图片链接（使用 `![描述](<url>)` 格式）

获取内容后，根据图片数量智能建议下一步操作：
- **图片 < 3**：强烈建议 → 执行 B（需要配图）
- **图片 3-10**：询问用户 → "文章有适量图片（X张）。添加更多插图？（是/否）"
- **图片 > 10**：建议 → 跳到 C（封面）- 图片充足，配图可选

### B - 配图（Beautification）

**条件步骤**：基于 A 步骤的图片数量和用户反馈。
1. **决策逻辑**（来自 A 步骤的建议）：
   - 如果图片 < 3：总是执行
   - 如果图片 3-10：仅当用户确认时执行
   - 如果图片 > 10：跳过（进入 C）
2. 分析 `draft.md` 找出需要视觉辅助的关键部分。
3. 调用 **`baoyu-article-illustrator`** 技能：
   - 识别插入点。
   - 生成高质量插图。
   - 插图保存到：`illustrations/{topic-slug}/illustration-*.png`
   - **编辑 `draft.md`** 插入图片，使用**绝对路径**：`![Alt text](/Users/roy/clawd/illustrations/{topic-slug}/illustration-1.png)`。
4. **更新草稿并保留现有图片**。

### C - 封面（Cover）

**必需步骤**：微信公众号文章需要 **2.35:1** 的封面（电影宽高比）。
1. 分析标题和内容。
2. 调用 **`baoyu-cover-image`** 技能：
   - **宽高比**：必须是 **2.35:1**（例如：2350×1000, 1880×800）
   - 提示："High quality, cinematic, 2.35:1, [主题]..."
   - 封面保存到：`cover-image/{topic-slug}/cover.png`
   - 记录 D 步骤所需的**绝对路径**

### D - 发布（Delivery）

使用准备好的素材执行发布脚本。

```bash
# 图片使用绝对路径
node bin/publish.js notion-publish-workspace/draft.md /Users/roy/clawd/cover-image/{topic-slug}/cover.png --digest "摘要"
```

**重要**：
- 草稿文件应该在 `notion-publish-workspace/` 中
- 草稿中的图片应使用**绝对路径**
- 封面图片路径应使用**绝对路径**

## 📂 目录结构

```
notion-publisher/
├── bin/
│   ├── publish.js         # 主发布脚本
│   ├── fetch.js           # Notion 内容获取
│   ├── search.js          # Notion 搜索
│   ├── debug_blocks.js   # 调试工具
│   └── debug_html.js     # 调试工具
├── package.json
├── SKILL.md              # 详细文档
└── README.md              # 本文件
```

## 🛠️ 可用脚本

| 脚本 | 描述 | 用法 |
|------|------|------|
| `bin/publish.js` | 主发布脚本 | `node bin/publish.js <draft或ID> <cover.png>` |
| `bin/fetch.js` | 获取 Notion 内容 | `node bin/fetch.js <PAGE_ID> > draft.md` |
| `bin/search.js` | 搜索 Notion 页面 | `node bin/search.js <query>` |
| `bin/debug_blocks.js` | 调试 Notion blocks | `node bin/debug_blocks.js <PAGE_ID>` |
| `bin/debug_html.js` | 调试 HTML 输出 | `node bin/debug_html.js <draft.md>` |

## ⚙️ 配置

### Notion API 版本

使用 Notion API 版本 `2025-09-03`（最新版本）。

### 微信公众号要求

- **账号类型**：必须是已认证服务号
- **IP 白名单**：必须。将服务器 IP 添加到微信公众平台 → 开发 → 基本配置 → IP 白名单

**常用 IP（用 `curl ifconfig.me` 检查）**：
- `13.192.166.27`
- `113.104.240.140`

## 🔧 故障排查

### 问题：Notion API 调用失败

**解决方案**：
- 检查 `notion_key` 是否正确
- 确认 Notion 集成已添加到页面（页面 → ... → 连接 → 你的集成）
- 检查网络连接

### 问题：微信 API 调用失败

**解决方案**：
- 检查 `wechat_appid` 和 `wechat_secret` 是否正确
- 确认 IP 地址在白名单中（错误代码 40164）
- 检查账号类型（必须是已认证服务号）

### 问题：图片上传失败

**解决方案**：
- 检查图片大小（微信限制：最大 5MB）
- 确认图片格式（支持 jpg, png, gif）
- 检查网络连接

## 📝 注意事项

- **图片路径**：发布时使用绝对路径（如 `/Users/roy/clawd/cover-image/{topic}/cover.png`）
- **封面宽高比**：微信必须为 2.35:1（如 2350×1000）
- **图片数量**：添加装饰前检查（A 步骤智能决策）
- **摘要限制**：最多 120 字符
- **API 频率限制**：注意 Notion 和微信 API 的调用频率限制

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🔗 相关链接

- [Notion API 文档](https://developers.notion.com/)
- [微信公众平台开发文档](https://developers.weixin.qq.com/doc/offiaccount/Getting_Started/Overview.html)
- [Clawdbot 文档](https://docs.clawd.bot)

## 💡 使用技巧

1. **批量处理**：创建脚本批量处理多篇文章
2. **模板化**：为不同类型的内容创建风格模板
3. **版本管理**：使用 Notion 的版本历史功能
4. **预览**：使用微信草稿箱功能在发布前预览

---

## 📦 完整发布套件

对于包含插图生成和封面创建的完整 ABCD 发布工作流，请查看：

- **[Notion2wechatMP](https://github.com/royrenwb/Notion2wechatMP)** - 包含所有依赖的完整发布套件
  - Notion Publisher（步骤 A 和 D）
  - baoyu-article-illustrator（步骤 B）
  - baoyu-cover-image（步骤 C）
