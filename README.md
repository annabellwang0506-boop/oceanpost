# 🚢 OCEANPOST 远洋发稿台

**把你已经写过的内容，变成 10 个海外平台上的新发布。**

好内容总在"孤岛"里：沉在 X 的时间线、Substack 的存档、YouTube 的描述栏——而每个新平台都要求你从头再写一遍。OCEANPOST 只做一件事：**把存量内容拉回来 → Agent 按目标平台的口味改写 → 你勾选账号，一键分发。**

| | |
|---|---|
| ✅ **浏览器内真实发布** | Bluesky / Mastodon 填上凭据即真发，舱单直接返回发布链接 |
| ✅ **零依赖单文件** | `index.html` 浏览器打开即用：不装环境、不起服务、不上传任何数据 |
| ✅ **凭据零留存** | 只存内存、刷新即清，不经过任何第三方服务器 |
| ✅ **10 平台矩阵逐家核实** | 每个平台的 API 通道与前置条件都标注核实时间（2026-12），不画饼 |

**🌐 在线版（不用下载任何东西）**：https://annabellwang0506-boop.github.io/oceanpost/

**快速体验（2 分钟）**：打开页面 → 账号舱位填一个 Substack 子域名（零门槛）→ 拉取内容 → 生成目标平台文案 → 填 Bluesky 凭据 → 一键分发，拿到真实发布链接。

## 工作流

```
源头（X / Substack / YouTube，每平台最多 3 账号）
   ↓  拉取已发布内容
AGENT 适配设置（语气 / 标签数 / 摘要优先 / 来源链接附注）
   ↓  按目标平台规则改写
目标平台（10 个，每平台最多 3 账号，勾选即分发）
   ↓
分发舱单（发布链接 / 交付包 / 失败重试）+ 全程日志
```

## 平台矩阵（2026-12 核实）

### 源头（拉取）

| 源头 | 方式 | 真实性 |
|---|---|---|
| Substack | 公开 RSS（经 rss2json 转接），拉取最近 20 篇 | ✅ 浏览器真实拉取 |
| YouTube | 官方 Data API（免费 API Key + 频道 ID），拉取最近 20 条 | ✅ 浏览器真实拉取 |
| X | 粘贴推文（`---` 分隔）或上传官方数据归档 `tweet.js`，本地解析 | ✅ 本地解析（读取 API 按量计费，故用免费归档路线） |

### 目标（分发）

| 平台 | 通道 | 前置条件 |
|---|---|---|
| **Bluesky** | ✅ 浏览器真实直发 | App Password（设置里生成） |
| **Mastodon** | ✅ 浏览器真实直发 | 实例域名 + Access Token（Preferences → Development） |
| Telegram | 命令即真发（Bot API 免费无审核） | Bot Token + 频道 ID，Bot 需为频道管理员 |
| Threads | 交付命令（两步 curl） | Meta App Review 通过后可服务端直发 |
| LinkedIn | 交付命令 | w_member_social 权限过审 |
| Facebook | 交付命令 | Page Access Token |
| Instagram | 交付命令（必须带图） | 商业账号 + 公开图片 URL |
| Pinterest | 交付命令（必须带图） | Access Token + Board ID + 图片 URL |
| Medium | 交付命令（创建草稿） | Integration Token |
| Reddit | 交付命令 | script 应用；免费档仅限非商业用途 |

"交付包" = 元数据一键复制 + 可在本地终端直接执行的 curl 命令 + 接入指引。浏览器跨域与平台审核是纯前端方案的硬边界，服务端版可全部升级为自动直发（见 Roadmap）。

## 快速开始

1. 下载或 clone 本仓库，浏览器直接打开 `index.html`（无需构建、无需服务器）
2. 展开「账号舱位」，填一个源头账号（推荐先填 Substack 子域名，零门槛）
3. 「拉取内容列表」→ 选中一条 → 「适配并生成目标平台文案」
4. 填 Bluesky / Mastodon 凭据 → 「一键分发」→ 舱单里拿到真实发布链接

> 凭据仅保留在浏览器内存中，不写入 localStorage，刷新即清除。纯前端页面不会把你的内容或凭据发送到任何第三方服务器（平台 API 调用除外）。

## 部署为在线页面（GitHub Pages）

这是纯静态单文件页面，开启 GitHub Pages 即可在线使用：

`Settings → Pages → Source: Deploy from a branch → main / (root) → Save`

之后访问 `https://<你的用户名>.github.io/<仓库名>/`。

## Roadmap

- [ ] 文案引擎 v1：规则版 → LLM（各平台一套风格 prompt）
- [ ] YouTube 字幕拉取：长视频自动转文稿（Caption API + OAuth）
- [ ] 服务端版：OAuth 凭据托管 + 服务端代执行，交付包 → 全自动直发
- [ ] 多用户 SaaS：用户授权自己的账号（产品化前提，也是 TikTok Direct Post 审计的资格条件）

## 诚实声明

- 各平台 API 政策以官方文档为准（本 README 标注核实于 2026-12，政策会变）
- Reddit 免费档仅限非商业用途；商用需与 Reddit 签约
- 本 MVP 为个人工作流工具；如需作为产品分发给他人使用，请逐一完成各平台的开发者审核

## License

MIT
