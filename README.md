> 🇨🇳 中文 · [🇬🇧 English](#english)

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


---

<a id="english"></a>

# 🚢 OCEANPOST — Ocean Publishing Desk

**Turn the content you've already written into new posts across 10 international platforms.**

Good content lives in silos: buried in your X timeline, your Substack archive, your YouTube descriptions — and every new platform demands you rewrite it from scratch. OCEANPOST does one thing: **pull existing content back → agent rewrites it for each target platform's conventions → check your accounts, distribute in one click.**

| | |
|---|---|
| ✅ **Real publishing from the browser** | Bluesky / Mastodon: add credentials and it genuinely posts — the manifest returns live links |
| ✅ **Single file, zero dependencies** | Open `index.html` and go: no installs, no server, nothing uploaded |
| ✅ **Credentials never stored** | Memory only, cleared on refresh, never touches any third-party server |
| ✅ **10-platform matrix, individually verified** | Every platform's API channel and prerequisites annotated with a verification date (2026-12) — no hand-waving |

**🌐 Live demo (nothing to download):** https://annabellwang0506-boop.github.io/oceanpost/

**Quick tour (2 min):** open the page → in Account Bays add a Substack subdomain (zero setup) → pull content → generate platform copy → add Bluesky credentials → distribute in one click and get a real post link.

## Workflow

```
Sources (X / Substack / YouTube, up to 3 accounts each)
   ↓  pull published content
AGENT adaptation settings (tone / hashtag count / summary-first / source-link note)
   ↓  rewrite per target-platform rules
Targets (10 platforms, up to 3 accounts each, check to distribute)
   ↓
Distribution manifest (post links / delivery packs / failed retries) + full log
```

## Platform matrix (verified 2026-12)

### Sources (pull)

| Source | Method | Authenticity |
|---|---|---|
| Substack | Public RSS (via rss2json), latest 20 posts | ✅ real browser pull |
| YouTube | Official Data API (free API key + channel ID), latest 20 items | ✅ real browser pull |
| X | Paste tweets (`---` separated) or upload official archive `tweet.js`, parsed locally | ✅ local parsing (read API is metered, so the free archive route) |

### Targets (distribute)

| Platform | Channel | Prerequisite |
|---|---|---|
| **Bluesky** | ✅ real direct posting from browser | App Password (generated in settings) |
| **Mastodon** | ✅ real direct posting from browser | Instance domain + Access Token (Preferences → Development) |
| Telegram | one-click real posting (Bot API, free, no review) | Bot Token + channel ID; bot must be channel admin |
| Threads | delivery pack (two-step curl) | direct posting available after Meta App Review |
| LinkedIn | delivery pack | w_member_social permission approved |
| Facebook | delivery pack | Page Access Token |
| Instagram | delivery pack (image required) | business account + public image URL |
| Pinterest | delivery pack (image required) | Access Token + Board ID + image URL |
| Medium | delivery pack (creates draft) | Integration Token |
| Reddit | delivery pack | script app; free tier is non-commercial only |

A "delivery pack" = one-click metadata copy + a curl command you can run directly in your local terminal + integration notes. Browser cross-origin limits and platform review are the hard boundaries of a pure-frontend approach; the server-side edition upgrades everything to fully automatic posting (see Roadmap).

## Quick start

1. Download or clone this repo, open `index.html` directly in a browser (no build, no server)
2. Expand "Account Bays", add one source account (Substack subdomain is the easiest)
3. "Pull content list" → pick one → "Adapt and generate platform copy"
4. Add Bluesky / Mastodon credentials → "One-click distribute" → get live post links in the manifest

> Credentials stay in browser memory only — never written to localStorage, cleared on refresh. The pure-frontend page never sends your content or credentials to any third-party server (platform API calls excepted).

## Hosting as a web page (GitHub Pages)

This is a static single-file page — enabling GitHub Pages makes it usable online:

`Settings → Pages → Source: Deploy from a branch → main / (root) → Save`

then visit `https://<your-username>.github.io/<repo-name>/`.

## Roadmap

- [ ] Copy engine v1: rule-based → LLM (one style prompt per platform)
- [ ] YouTube subtitle pull: auto-transcript long videos (Caption API + OAuth)
- [ ] Server-side edition: hosted OAuth credentials + server-executed posting, delivery packs → full automation
- [ ] Multi-user SaaS: users authorize their own accounts (the productization prerequisite, also the qualification condition for the TikTok Direct Post audit)

## Honest notes

- Platform API policies follow official docs (this README's annotations verified 2026-12; policies change)
- Reddit's free tier is non-commercial only; commercial use requires a Reddit agreement
- This MVP is a personal workflow tool; distributing it as a product requires completing each platform's developer review

## License

MIT
