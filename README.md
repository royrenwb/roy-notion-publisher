# Notion Publisher

One-command publishing tool for Notion content to WeChat Official Account.

## 📦 Overview

Notion Publisher is the final executor in a publishing workflow, designed to publish articles from Notion pages or local Markdown files directly to WeChat Official Account (微信公众号).

## ✨ Features

- **Flexible Input**: Supports publishing from Notion Page ID or local Markdown file
- **Smart Image Handling**:
  - Auto-detects image count from Notion pages
  - Intelligently recommends whether to add AI illustrations
  - Preserves all existing images in original format
  - Automatically downloads remote images, uploads local images, and replaces links with WeChat URLs
- **WeChat Optimized**: Applies clean, readable CSS styles to the output
- **Digest Support**: Accepts custom digest/summary

## 📋 Dependencies

This tool works as part of a larger publishing workflow. For the complete ABCD workflow (Acquisition → Beautification → Cover → Delivery), you may also need:

| Skill | Purpose | Link |
|-------|---------|------|
| **baoyu-article-illustrator** | Smart article illustration with 20+ styles | [Link to be added] |
| **baoyu-cover-image** | Cover image generation with 5D customization system | [Link to be added] |

**Note**: Notion Publisher can be used independently for the A and D steps, but the B and C steps require the skills above.

## 🚀 Quick Start

### 1. Installation

```bash
cd notion-publisher
npm install
```

### 2. Configuration

Create configuration file `~/.config/notion-publisher/config.json`:

```json
{
  "notion_key": "ntn_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "wechat_appid": "wxXXXXXXXXXXXXXX",
  "wechat_secret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "author": "Your Name"
}
```

**Getting Configuration Info:**

- **Notion Key**: Login to Notion → Setting & Members → My connections → Developer integrations → Create integration → Copy Internal Integration Token
- **WeChat AppID & Secret**: Login to WeChat Official Account Platform → Development → Basic Configuration → Developer ID (AppID) and Developer Password (AppSecret)

### 3. Usage

#### From Local File (Recommended)

```bash
node bin/publish.js ./draft.md cover.png --digest "Summary"
```

#### From Notion Page ID

```bash
node bin/publish.js <PAGE_ID> cover.png --digest "Summary"
```

## 📖 Workflow (ABCD)

To publish a high-quality article, follow this sequence:

### 📊 Image Count Check (Smart Decision Point)

When executing Step A, automatically determine whether to proceed to Step B:

| Image Count | Recommendation | Action |
|-------------|---------------|--------|
| **0-2** | ⚠️ Insufficient | Proceed to B (add 2-4 illustrations) |
| **3-5** | 🔶 Moderate | Ask user: "Add more illustrations? (yes/no)" |
| **6-10** | 🟡 Balanced | Ask user: "Enhance with AI illustrations? (yes/no)" |
| **11+** | ✅ Sufficient | Skip B, proceed to C (cover only) |

**Important**:
- Always report image count to user: "Article contains X images"
- Wait for user confirmation when image count is 3-10
- Auto-skip when image count > 10 (inform user of decision)

### A - Acquisition (拉取)

Fetch the content.
- If from Notion: Fetch via Notion API, preserving **all existing images**
- Use `jq` or API helper to convert Notion blocks to Markdown
- **Critical**: Auto-detect and count all images in the page
- Export to: `notion-publish-workspace/draft.md`
- **Report to user**: "Article contains X images"
- **Goal**: Get a local `draft.md` file that we can edit, with all image links preserved

After fetching content, intelligently suggest next steps based on image count:
- **Images < 3**: Strongly recommend → Proceed to B (Beautification needed)
- **Images 3-10**: Ask user → "Article has moderate images (X). Add more illustrations? (yes/no)"
- **Images > 10**: Suggest → Skip to C (Cover) - ample images present

### B - Beautification (配图)

**Conditional Step**: Based on image count and user feedback from Step A.
1. **Decision logic** (from Step A recommendations):
   - If images < 3: Always proceed
   - If images 3-10: Proceed only if user confirms
   - If images > 10: Skip (proceed to C)
2. Analyze `draft.md` for key sections needing visuals.
3. Call **`baoyu-article-illustrator`** skill:
   - Identify insertion points.
   - Generate high-quality illustrations.
   - Illustrations are saved to: `illustrations/{topic-slug}/illustration-*.png`
   - **Edit `draft.md`** to insert images using **absolute paths**: `![Alt text](/Users/roy/clawd/illustrations/{topic-slug}/illustration-1.png)`.
4. **Update draft with new illustrations** while preserving existing images.

### C - Cover (封面)

**Mandatory**: WeChat articles need a **2.35:1** cover (cinematic aspect ratio).
1. Analyze title and content.
2. Call **`baoyu-cover-image`** skill:
   - **Aspect ratio**: Must be **2.35:1** (e.g., 2350×1000, 1880×800)
   - Prompt: "High quality, cinematic, 2.35:1, [Topic]..."
   - Cover is saved to: `cover-image/{topic-slug}/cover.png`
   - Note the **absolute path** for Step D

### D - Delivery (发布)

Execute the publisher script with the prepared assets.

```bash
# Use absolute paths for images
node bin/publish.js notion-publish-workspace/draft.md /Users/roy/clawd/cover-image/{topic-slug}/cover.png --digest "Summary"
```

**Important**:
- Draft file should be in `notion-publish-workspace/`
- Images in draft should use **absolute paths**
- Cover image path should be **absolute**

## 📂 Directory Structure

```
notion-publisher/
├── bin/
│   ├── publish.js         # Main publishing script
│   ├── fetch.js           # Notion content fetcher
│   ├── search.js          # Notion search
│   ├── debug_blocks.js   # Debug tool
│   └── debug_html.js     # Debug tool
├── package.json
├── SKILL.md              # Detailed documentation
└── README.md              # This file
```

## 🛠️ Available Scripts

| Script | Description | Usage |
|--------|-------------|-------|
| `bin/publish.js` | Main publishing script | `node bin/publish.js <draft_or_id> <cover.png>` |
| `bin/fetch.js` | Fetch Notion content | `node bin/fetch.js <PAGE_ID> > draft.md` |
| `bin/search.js` | Search Notion pages | `node bin/search.js <query>` |
| `bin/debug_blocks.js` | Debug Notion blocks | `node bin/debug_blocks.js <PAGE_ID>` |
| `bin/debug_html.js` | Debug HTML output | `node bin/debug_html.js <draft.md>` |

## ⚙️ Configuration

### Notion API Version

Uses Notion API version `2025-09-03` (latest).

### WeChat Requirements

- **Account Type**: Must be a verified service account (已认证服务号)
- **IP Whitelist**: Required. Add your server IP(s) to WeChat Official Account Platform → Development → Basic Configuration → IP Whitelist

**Common IPs (check with `curl ifconfig.me`):**
- `13.192.166.27`
- `113.104.240.140`

## 🔧 Troubleshooting

### Issue: Notion API call failed

**Solution:**
- Check if `notion_key` is correct
- Confirm Notion integration is added to the page (Page → ... → Connections → your integration)
- Check network connection

### Issue: WeChat API call failed

**Solution:**
- Check if `wechat_appid` and `wechat_secret` are correct
- Confirm IP address is in whitelist (error code 40164)
- Check account type (must be verified service account)

### Issue: Image upload failed

**Solution:**
- Check image size (WeChat limit: max 5MB)
- Confirm image format (jpg, png, gif supported)
- Check network connection

## 📝 Notes

- **Image Paths**: Use absolute paths when publishing (e.g., `/Users/roy/clawd/cover-image/{topic}/cover.png`)
- **Cover Aspect Ratio**: Must be 2.35:1 for WeChat (e.g., 2350×1000)
- **Image Count**: Check before adding decorations (smart decision at Step A)
- **Digest Limit**: Max 120 characters
- **API Rate Limits**: Be aware of Notion and WeChat API rate limits

## 🤝 Contributing

Welcome to submit issues and pull requests!

## 📄 License

MIT License

## 🔗 Related Links

- [Notion API Documentation](https://developers.notion.com/)
- [WeChat Official Account Development Docs](https://developers.weixin.qq.com/doc/offiaccount/Getting_Started/Overview.html)
- [Clawdbot Documentation](https://docs.clawd.bot)

## 💡 Usage Tips

1. **Batch Processing**: Create scripts to process multiple articles
2. **Templates**: Create style templates for different content types
3. **Version Management**: Use Notion's version history feature
4. **Preview**: Use WeChat's draft box feature for previewing before publishing

---

## 📦 Complete Publishing Suite

For the complete ABCD publishing workflow including illustration generation and cover creation, see:

- **[Notion2wechatMP](https://github.com/royrenwb/Notion2wechatMP)** - Full publishing suite with all dependencies
  - Notion Publisher (Step A & D)
  - baoyu-article-illustrator (Step B)
  - baoyu-cover-image (Step C)
