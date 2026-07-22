# GitHub Profile README 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在本地生成一份可直接发布到 `yearth/yearth` 的中文版 GitHub Profile README，以及包含真实头像和项目样本的静态 Hero 资产。

**Architecture:** `README.md` 承担全部可搜索、可复制、可点击的履历内容；`assets/readme/profile-hero.svg` 是可编辑视觉源，引用仓库内头像快照，渲染后生成 GitHub 实际加载的 `profile-hero.png`。实现阶段只产出并验证本地文件，不创建远程仓库、不修改 GitHub Bio、不调整置顶仓库。

**Tech Stack:** GitHub Flavored Markdown、SVG 1.1、PNG、`@resvg/resvg-js@2.6.2`、GitHub CLI、macOS `sips`、`xmllint`

## Global Constraints

- 中文为主，不做中英文逐段重复。
- 主身份固定为“前端 / 产品工程师”，AI 工具与开源贡献作为差异化能力。
- 不公开邮箱、在线简历或其他求职联系方式。
- 不展示 PR 数量、合并数量、评审状态、贡献排行榜或其他动态数字。
- 不使用 GitHub Stats、访客计数器、动态 GIF、远程字体或第三方统计服务。
- 开源参与只列出 `Vercel Labs / Skills`、`MoonshotAI / Kimi Code`、`cosmtrek / Mindwalk`、`yusukebe / ax`。
- Hero 使用 `1200 × 440` 画布，GitHub 实际嵌入 PNG；SVG 保留为可编辑源。
- 所有 README 视觉资源使用仓库内相对路径。
- 本计划不得创建 `yearth/yearth` 远程仓库，不得推送，不得修改 GitHub 资料。

## 文件结构

- Create: `README.md` — GitHub Profile 的可访问正文、项目链接与开源参与列表。
- Create: `assets/readme/avatar.png` — `yearth` 当前 GitHub 头像的本地快照。
- Create: `assets/readme/profile-hero.svg` — Hero 的可编辑源文件。
- Create: `assets/readme/profile-hero.png` — README 实际加载的静态视觉资产。
- Modify: `docs/superpowers/specs/2026-07-22-github-profile-design.md` — 将设计状态从“等待书面规格审阅”更新为“已批准，进入本地实现”。

---

### Task 1: Profile 正文

**Files:**
- Create: `README.md`
- Modify: `docs/superpowers/specs/2026-07-22-github-profile-design.md:4`

**Interfaces:**
- Consumes: 已批准设计规格中的定位、三项个人作品和四个上游仓库。
- Produces: 只依赖 `assets/readme/profile-hero.png` 的完整 Profile Markdown；Task 2 负责补齐该图片。

- [ ] **Step 1: 运行正文缺失检查，确认当前基线失败**

Run:

```bash
test -f README.md
```

Expected: 退出码为 `1`，因为 `README.md` 尚不存在。

- [ ] **Step 2: 写入完整 README**

Create `README.md`:

```markdown
<p align="center">
  <img src="./assets/readme/profile-hero.png" width="100%" alt="初心 Yearth — 前端 / 产品工程师，关注 AI 工具与开源贡献" />
</p>

## 我的作品

### [palbreed](https://github.com/yearth/palbreed)

从真实离线数据中搜索最短物种路线，并为玩家和 AI Agent 提供稳定、可解释的结构化输出。

`TypeScript` · `CLI` · `Graph Search` · `AI Skill`

### [kimiusage](https://github.com/yearth/kimiusage)

解析本地 Kimi Code 会话记录，在不上传数据的前提下生成按日、周、月和会话聚合的 Token 与成本报告。

`JavaScript` · `Local Data` · `CLI`

### [Mineradio](https://github.com/yearth/Mineradio)

围绕沉浸式音乐体验推进 macOS 适配、测试护栏与大型 Electron 模块的渐进式架构拆分。

`Electron` · `macOS` · `Testing` · `Architecture`

## 开源参与

- [Vercel Labs / Skills](https://github.com/vercel-labs/skills)
- [MoonshotAI / Kimi Code](https://github.com/MoonshotAI/kimi-code)
- [cosmtrek / Mindwalk](https://github.com/cosmtrek/mindwalk)
- [yusukebe / ax](https://github.com/yusukebe/ax)

---

<p align="center"><code>build → verify → contribute → repeat</code></p>
```

- [ ] **Step 3: 更新设计规格状态**

Replace the status line in `docs/superpowers/specs/2026-07-22-github-profile-design.md` with:

```markdown
状态：设计规格已批准，进入本地实现
```

- [ ] **Step 4: 验证正文边界与七个仓库链接**

Run:

```bash
test "$(rg -o 'https://github.com/' README.md | wc -l | tr -d ' ')" -eq 7
if rg -n 'PR 数量|合并数量|评审状态|GitHub Stats|访客计数|mailto:' README.md; then exit 1; fi
for repo in yearth/palbreed yearth/kimiusage yearth/Mineradio vercel-labs/skills MoonshotAI/kimi-code cosmtrek/mindwalk yusukebe/ax; do gh repo view "$repo" --json nameWithOwner >/dev/null; done
```

Expected: 三条命令均以退出码 `0` 结束且无错误输出。

- [ ] **Step 5: 提交正文**

```bash
git add README.md docs/superpowers/specs/2026-07-22-github-profile-design.md
git commit -m "feat: add GitHub profile content"
```

Expected: 产生一个只包含正文与规格状态更新的提交。

---

### Task 2: Hero 视觉资产

**Files:**
- Create: `assets/readme/avatar.png`
- Create: `assets/readme/profile-hero.svg`
- Create: `assets/readme/profile-hero.png`

**Interfaces:**
- Consumes: Task 1 在 `README.md` 中固定的 `./assets/readme/profile-hero.png` 路径，以及 GitHub 用户 `yearth` 的当前头像。
- Produces: `1200 × 440` PNG 和对应 SVG 源；README 不需要任何远程图片服务即可显示 Hero。

- [ ] **Step 1: 运行资产缺失检查，确认当前基线失败**

Run:

```bash
test -f assets/readme/avatar.png && test -f assets/readme/profile-hero.svg && test -f assets/readme/profile-hero.png
```

Expected: 退出码为 `1`，因为三个资产尚不存在。

- [ ] **Step 2: 下载头像快照**

Run:

```bash
mkdir -p assets/readme
PROFILE_AVATAR_SOURCE="$(mktemp -t profile-avatar)"
curl --fail --location 'https://avatars.githubusercontent.com/u/12742400?v=4' --output "$PROFILE_AVATAR_SOURCE"
sips -s format png "$PROFILE_AVATAR_SOURCE" --out assets/readme/avatar.png
trash "$PROFILE_AVATAR_SOURCE"
file assets/readme/avatar.png
```

Expected: `curl` 与 `sips` 成功，`file` 输出包含 `PNG image data`，临时 JPEG 被移入废纸篓。

- [ ] **Step 3: 写入 Hero SVG 源**

Create `assets/readme/profile-hero.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="1200" height="440" viewBox="0 0 1200 440" role="img" aria-labelledby="title desc">
  <title id="title">初心 Yearth 的 GitHub Profile</title>
  <desc id="desc">前端与产品工程师，关注 AI 工具、真实用户体验和开源协作</desc>
  <defs>
    <clipPath id="avatar-clip"><circle cx="122" cy="178" r="66" /></clipPath>
    <linearGradient id="panel" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#161B22" />
      <stop offset="1" stop-color="#111820" />
    </linearGradient>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M 32 0 L 0 0 0 32" fill="none" stroke="#30363D" stroke-width="1" opacity="0.24" />
    </pattern>
  </defs>

  <rect x="1" y="1" width="1198" height="438" rx="18" fill="#0D1117" stroke="#30363D" stroke-width="2" />
  <rect x="2" y="2" width="1196" height="436" rx="17" fill="url(#grid)" opacity="0.55" />
  <rect x="0" y="0" width="1200" height="5" rx="3" fill="#55D6BE" />

  <g font-family="ui-monospace, SFMono-Regular, Menlo, monospace">
    <circle cx="122" cy="178" r="72" fill="#161B22" stroke="#55D6BE" stroke-width="2" />
    <image x="56" y="112" width="132" height="132" href="avatar.png" xlink:href="avatar.png" preserveAspectRatio="xMidYMid slice" clip-path="url(#avatar-clip)" />
    <circle cx="171" cy="227" r="10" fill="#55D6BE" stroke="#0D1117" stroke-width="5" />

    <text x="226" y="84" fill="#55D6BE" font-size="17" font-weight="600" letter-spacing="2">FRONTEND × OPEN SOURCE × AI TOOLS</text>
    <text x="226" y="144" fill="#F0F6FC" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="42" font-weight="700">初心 Yearth</text>
    <text x="226" y="184" fill="#F3AD4C" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="21" font-weight="600">前端 / 产品工程师 · AI 工具与开源贡献者</text>
    <text x="226" y="226" fill="#C9D1D9" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="18">
      <tspan x="226" dy="0">关注复杂交互、工程正确性与真实用户体验，</tspan>
      <tspan x="226" dy="30">也持续参与 AI Agent 与开发者工具的开源建设。</tspan>
    </text>
    <text x="56" y="350" fill="#8B949E" font-size="15">$ build --for real-users</text>
    <rect x="56" y="370" width="515" height="1" fill="#30363D" />
    <text x="56" y="404" fill="#8B949E" font-size="14">build → verify → contribute → repeat</text>
  </g>

  <g font-family="ui-monospace, SFMono-Regular, Menlo, monospace">
    <rect x="704" y="48" width="438" height="154" rx="12" fill="url(#panel)" stroke="#30363D" />
    <circle cx="730" cy="75" r="5" fill="#55D6BE" />
    <text x="748" y="81" fill="#F0F6FC" font-size="19" font-weight="700">palbreed</text>
    <text x="1112" y="81" fill="#8B949E" font-size="13" text-anchor="end">CLI × AI Skill</text>
    <text x="730" y="119" fill="#55D6BE" font-size="15">route found</text>
    <text x="730" y="148" fill="#C9D1D9" font-size="16">A → B → target</text>
    <text x="730" y="177" fill="#8B949E" font-size="13">offline · shortest path · explainable</text>

    <rect x="704" y="222" width="438" height="154" rx="12" fill="url(#panel)" stroke="#30363D" />
    <circle cx="730" cy="249" r="5" fill="#F3AD4C" />
    <text x="748" y="255" fill="#F0F6FC" font-size="19" font-weight="700">kimiusage</text>
    <text x="1112" y="255" fill="#8B949E" font-size="13" text-anchor="end">offline × private</text>
    <text x="730" y="293" fill="#F3AD4C" font-size="15">local usage report</text>
    <text x="730" y="322" fill="#C9D1D9" font-size="16">daily · weekly · monthly</text>
    <text x="730" y="351" fill="#8B949E" font-size="13">tokens · cost · sessions</text>
  </g>
</svg>
```

- [ ] **Step 4: 验证 SVG 是安全、完整的 XML**

Run:

```bash
xmllint --noout assets/readme/profile-hero.svg
if rg -n '<script|foreignObject|https?://.*\.(woff|ttf)|href="https?://' assets/readme/profile-hero.svg; then exit 1; fi
```

Expected: `xmllint` 无输出；安全扫描不产生匹配，整体退出码为 `0`。

- [ ] **Step 5: 使用隔离的临时依赖渲染 PNG**

Run:

```bash
PROFILE_RENDER_DIR="$(mktemp -d)"
npm install --silent --prefix "$PROFILE_RENDER_DIR" @resvg/resvg-js@2.6.2
NODE_PATH="$PROFILE_RENDER_DIR/node_modules" PROFILE_PROJECT_ROOT="$PWD" node <<'NODE'
const fs = require('node:fs')
const path = require('node:path')
const { Resvg } = require('@resvg/resvg-js')

const root = process.env.PROFILE_PROJECT_ROOT
const assetDir = path.join(root, 'assets/readme')
const avatar = fs.readFileSync(path.join(assetDir, 'avatar.png')).toString('base64')
const source = fs.readFileSync(path.join(assetDir, 'profile-hero.svg'), 'utf8')
const svg = source
  .replace('href="avatar.png"', `href="data:image/png;base64,${avatar}"`)
  .replace('xlink:href="avatar.png"', '')

if (!svg.includes('data:image/png;base64,')) throw new Error('avatar embedding failed')

const renderer = new Resvg(svg, {
  fitTo: { mode: 'width', value: 1200 },
  font: { loadSystemFonts: true },
})
const png = renderer.render().asPng()
fs.writeFileSync(path.join(assetDir, 'profile-hero.png'), png)
NODE
trash "$PROFILE_RENDER_DIR"
```

Expected: 生成 `assets/readme/profile-hero.png`，临时 npm 目录被移入废纸篓，仓库内不出现 `package.json`、锁文件或 `node_modules`。

- [ ] **Step 6: 验证 PNG 尺寸、格式和体积**

Run:

```bash
file assets/readme/profile-hero.png
sips -g pixelWidth -g pixelHeight assets/readme/profile-hero.png
test "$(stat -f%z assets/readme/profile-hero.png)" -lt 2097152
```

Expected: `file` 输出包含 `PNG image data`；`sips` 输出 `pixelWidth: 1200` 与 `pixelHeight: 440`；文件小于 `2 MiB`。

- [ ] **Step 7: 提交 Hero 资产**

```bash
git add assets/readme/avatar.png assets/readme/profile-hero.svg assets/readme/profile-hero.png
git commit -m "feat: add GitHub profile hero"
```

Expected: 产生一个只包含三个视觉资产的提交。

---

### Task 3: GitHub 渲染与最终验收

**Files:**
- Verify: `README.md`
- Verify: `assets/readme/avatar.png`
- Verify: `assets/readme/profile-hero.svg`
- Verify: `assets/readme/profile-hero.png`

**Interfaces:**
- Consumes: Tasks 1–2 的完整本地产物。
- Produces: 可供用户视觉预览和后续发布确认的干净本地 `main` 分支。

- [ ] **Step 1: 请求 GitHub Markdown API 验证 GFM 可解析**

Run:

```bash
PROFILE_MARKDOWN_HTML="$(mktemp)"
gh api markdown --method POST -f mode=gfm -f context=yearth/yearth -f text="$(<README.md)" > "$PROFILE_MARKDOWN_HTML"
rg -n 'assets/readme/profile-hero.png|yearth/palbreed|vercel-labs/skills' "$PROFILE_MARKDOWN_HTML"
trash "$PROFILE_MARKDOWN_HTML"
```

Expected: API 成功返回 HTML，三类关键链接均能在渲染结果中找到，临时文件被移入废纸篓。

- [ ] **Step 2: 运行全量静态验收**

Run:

```bash
git diff --check HEAD~2..HEAD
test -f README.md
test -f assets/readme/avatar.png
test -f assets/readme/profile-hero.svg
test -f assets/readme/profile-hero.png
xmllint --noout assets/readme/profile-hero.svg
test "$(stat -f%z assets/readme/profile-hero.png)" -lt 2097152
git status --short
```

Expected: 所有检查退出码为 `0`；`git status --short` 无输出。

- [ ] **Step 3: 视觉检查 Hero**

使用本地图片查看器打开 `assets/readme/profile-hero.png`，分别以约 `900px` 与 `360px` 显示宽度检查：

- 头像没有裁切变形。
- 姓名、职业定位和两行核心描述没有重叠。
- 两张项目样本卡片文字完整。
- 浅色和深色外围背景下，Hero 边界都清晰。

Expected: 四项均通过；视觉调整只允许修改 `profile-hero.svg` 后重新执行 Task 2 Steps 4–6，不改动已批准文案和信息结构。

- [ ] **Step 4: 向用户交付本地预览**

交付内容必须包含：

- `README.md` 的可点击本地路径。
- `profile-hero.png` 的内嵌预览。
- 两个实现提交的短 SHA。
- 明确说明尚未创建远程仓库、尚未修改 Bio、尚未调整置顶仓库。
- 请求用户对视觉稿做最终验收，再单独确认发布动作。
