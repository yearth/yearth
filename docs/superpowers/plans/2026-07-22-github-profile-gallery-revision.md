# GitHub Profile 作品集画廊修订实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将当前已发布的“Hero + 纵向 Markdown”Profile 改造成已确认的方案 C：三件作品 artifact wall、并列项目画廊，以及无外框的 B × C 开源轨迹卡片。

**Architecture:** `README.md` 只负责编排语义标题、视觉资产和可点击降级链接。`profile-hero.svg` 是包含本地头像的可编辑源，并渲染为 `profile-hero.png`；`project-gallery.svg` 和 `open-source-trace.svg` 直接作为 GitHub-safe 矢量资产嵌入。所有项目与上游仓库在图片之外保留 Markdown 链接，保证移动端和图片失败时仍能导航。

**Tech Stack:** GitHub Flavored Markdown、SVG 1.1、PNG、`@resvg/resvg-js@2.6.2`、GitHub CLI、`xmllint`、macOS `sips`

## Global Constraints

- 中文为主，主身份固定为“前端 / 产品工程师”。
- 不公开邮箱、在线简历或其他求职联系方式。
- 不展示 PR 数量、合并数量、评审状态、贡献排行榜或动态统计。
- 不使用 GitHub Stats、动态 GIF、远程字体、远程图片或第三方统计服务。
- Hero 必须包含头像、固定定位文案和 `palbreed`、`kimiusage`、`Mineradio` 三张 artifact 卡片。
- 项目画廊必须并列展示三个个人作品，并在图片外保留三个独立链接。
- 开源区域必须使用无外框的纵向轨迹与四张分层仓库卡片。
- 开源区域不得包含模拟终端标题栏、`SELECTED REPOSITORIES`、`$ ls ~/open-source/trace`、`build → verify → contribute` 或设计说明卡。
- 所有 SVG 使用 `1200` 单位宽 `viewBox`，包含 `<title>` 与 `<desc>`，不包含 `<script>`、`foreignObject` 或远程资源。
- 本计划只完成本地实现与验证，不推送 `yearth/yearth`，不修改 Bio，不调整置顶仓库。

## 文件结构

- Modify: `README.md` — 编排完整画廊 Profile 与七个降级链接。
- Modify: `assets/readme/profile-hero.svg` — 从双卡 Hero 改为三件作品 artifact wall。
- Modify: `assets/readme/profile-hero.png` — 从新 SVG 渲染的发布版 Hero。
- Create: `assets/readme/project-gallery.svg` — 三张并列个人作品卡片。
- Create: `assets/readme/open-source-trace.svg` — 无外框 B × C 开源轨迹。
- Modify: `docs/superpowers/specs/2026-07-22-github-profile-design.md:4` — 标记画廊版已完成本地实现、等待视觉验收。

---

### Task 1: 三件作品 Hero

**Files:**
- Modify: `assets/readme/profile-hero.svg`
- Modify: `assets/readme/profile-hero.png`

**Interfaces:**
- Consumes: `assets/readme/avatar.png` 与设计规格中的固定身份文案。
- Produces: `1200 × 610` 的 `profile-hero.png`，供 Task 4 的 README 首屏使用。

- [ ] **Step 1: 运行新版 Hero 基线检查，确认当前版本失败**

Run:

```bash
rg -q 'Mineradio' assets/readme/profile-hero.svg
test "$(sips -g pixelHeight assets/readme/profile-hero.png | awk '/pixelHeight/{print $2}')" -eq 610
```

Expected: 至少一条命令退出码为 `1`；当前 Hero 没有第三张 `Mineradio` 卡片且高度为 `440`。

- [ ] **Step 2: 用三件作品墙替换 Hero SVG**

Replace `assets/readme/profile-hero.svg` with:

```svg
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="1200" height="610" viewBox="0 0 1200 610" role="img" aria-labelledby="title desc">
  <title id="title">初心 Yearth 的 GitHub Profile</title>
  <desc id="desc">前端与产品工程师，展示 palbreed、kimiusage、Mineradio 三件作品以及 AI 工具与开源方向</desc>
  <defs>
    <clipPath id="avatar-clip"><rect x="58" y="52" width="104" height="104" rx="26" /></clipPath>
    <linearGradient id="panel" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#161B22" />
      <stop offset="1" stop-color="#111820" />
    </linearGradient>
    <pattern id="grid" width="30" height="30" patternUnits="userSpaceOnUse">
      <path d="M 30 0 L 0 0 0 30" fill="none" stroke="#30363D" stroke-width="1" opacity="0.24" />
    </pattern>
  </defs>

  <rect x="1" y="1" width="1198" height="608" rx="20" fill="#0D1117" stroke="#30363D" stroke-width="2" />
  <rect x="2" y="2" width="1196" height="606" rx="19" fill="url(#grid)" opacity="0.54" />
  <rect x="0" y="0" width="1200" height="5" rx="3" fill="#55D6BE" />

  <rect x="54" y="48" width="112" height="112" rx="29" fill="#161B22" stroke="#55D6BE" stroke-width="2" />
  <image x="58" y="52" width="104" height="104" href="avatar.png" xlink:href="avatar.png" preserveAspectRatio="xMidYMid slice" clip-path="url(#avatar-clip)" />
  <circle cx="154" cy="148" r="10" fill="#55D6BE" stroke="#0D1117" stroke-width="5" />

  <g font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif">
    <text x="190" y="73" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18" font-weight="600" letter-spacing="2">FRONTEND × OPEN SOURCE × AI TOOLS</text>
    <text x="190" y="122" fill="#F0F6FC" font-size="46" font-weight="700">初心 Yearth</text>
    <text x="190" y="158" fill="#F3AD4C" font-size="24" font-weight="600">前端 / 产品工程师 · AI 工具与开源贡献者</text>
    <text x="58" y="218" fill="#C9D1D9" font-size="23">
      <tspan x="58" dy="0">关注复杂交互、工程正确性与真实用户体验，也持续参与</tspan>
      <tspan fill="#F3AD4C"> AI Agent</tspan><tspan fill="#C9D1D9"> 与开发者工具的开源建设。</tspan>
    </text>
  </g>

  <g transform="rotate(-1.4 221 428)">
    <rect x="56" y="320" width="346" height="216" rx="14" fill="url(#panel)" stroke="#30363D" />
    <text x="84" y="362" fill="#58A6FF" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="20" font-weight="700">palbreed</text>
    <text x="84" y="404" fill="#F0F6FC" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="25" font-weight="700">离线最短配种路线</text>
    <text x="84" y="438" fill="#8B949E" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="19">面向玩家与 AI Agent 的</text>
    <text x="84" y="466" fill="#8B949E" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="19">确定性路线规划。</text>
    <text x="84" y="510" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">CLI × AI Skill</text>
  </g>

  <g transform="rotate(.9 600 405)">
    <rect x="427" y="294" width="346" height="216" rx="14" fill="url(#panel)" stroke="#30363D" />
    <text x="455" y="336" fill="#58A6FF" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="20" font-weight="700">kimiusage</text>
    <text x="455" y="378" fill="#F0F6FC" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="25" font-weight="700">本地用量报告</text>
    <text x="455" y="412" fill="#8B949E" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="19">离线读取 Kimi Code 会话，</text>
    <text x="455" y="440" fill="#8B949E" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="19">按日、周、月与会话汇总。</text>
    <text x="455" y="484" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">offline × private</text>
  </g>

  <g transform="rotate(1.5 973 430)">
    <rect x="798" y="322" width="346" height="216" rx="14" fill="url(#panel)" stroke="#30363D" />
    <text x="826" y="364" fill="#58A6FF" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="20" font-weight="700">Mineradio</text>
    <text x="826" y="406" fill="#F0F6FC" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="25" font-weight="700">沉浸式音乐空间</text>
    <text x="826" y="440" fill="#8B949E" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="19">macOS 预览、电影感视觉</text>
    <text x="826" y="468" fill="#8B949E" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif" font-size="19">与渐进式架构重构。</text>
    <text x="826" y="512" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">Electron × macOS</text>
  </g>
</svg>
```

- [ ] **Step 3: 验证新版 Hero SVG 安全且内容完整**

Run:

```bash
xmllint --noout assets/readme/profile-hero.svg
for project in palbreed kimiusage Mineradio; do rg -q "$project" assets/readme/profile-hero.svg; done
if rg -n '<script|foreignObject|href="https?://|@import' assets/readme/profile-hero.svg; then exit 1; fi
```

Expected: 所有命令退出码为 `0`，安全扫描无匹配。

- [ ] **Step 4: 将头像嵌入并渲染发布版 PNG**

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
fs.writeFileSync(path.join(assetDir, 'profile-hero.png'), renderer.render().asPng())
NODE
trash "$PROFILE_RENDER_DIR"
```

Expected: `assets/readme/profile-hero.png` 被更新，仓库内不出现 npm 清单、锁文件或 `node_modules`。

- [ ] **Step 5: 验证 Hero PNG 尺寸与体积**

Run:

```bash
file assets/readme/profile-hero.png
sips -g pixelWidth -g pixelHeight assets/readme/profile-hero.png
test "$(stat -f%z assets/readme/profile-hero.png)" -lt 2097152
```

Expected: PNG 为 `1200 × 610` 且小于 `2 MiB`。

- [ ] **Step 6: 提交 Hero 修订**

```bash
git add assets/readme/profile-hero.svg assets/readme/profile-hero.png
git commit -m "feat: expand GitHub profile hero gallery"
```

Expected: 提交只包含 Hero 源与发布图片。

---

### Task 2: 三卡作品画廊

**Files:**
- Create: `assets/readme/project-gallery.svg`

**Interfaces:**
- Consumes: 设计规格中的三个个人作品文案与现有视觉色板。
- Produces: `1200 × 340` 的矢量作品板，供 Task 4 全宽嵌入。

- [ ] **Step 1: 运行画廊资产缺失检查，确认当前基线失败**

Run:

```bash
test -f assets/readme/project-gallery.svg
```

Expected: 退出码为 `1`。

- [ ] **Step 2: 创建三卡作品画廊 SVG**

Create `assets/readme/project-gallery.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="340" viewBox="0 0 1200 340" role="img" aria-labelledby="title desc">
  <title id="title">Yearth 的三个个人作品</title>
  <desc id="desc">palbreed、kimiusage 和 Mineradio 的并列作品卡片</desc>
  <defs>
    <linearGradient id="card" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#161B22" /><stop offset="1" stop-color="#111820" /></linearGradient>
  </defs>

  <g font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif">
    <g transform="translate(18 16) rotate(-.7 184 154)">
      <rect width="372" height="308" rx="16" fill="url(#card)" stroke="#30363D" />
      <rect x="0" y="0" width="372" height="5" rx="3" fill="#55D6BE" />
      <text x="28" y="50" fill="#58A6FF" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">palbreed</text>
      <text x="28" y="98" fill="#F0F6FC" font-size="27" font-weight="700">最短物种路线</text>
      <text x="28" y="140" fill="#8B949E" font-size="20">从真实离线数据中搜索路线，</text>
      <text x="28" y="171" fill="#8B949E" font-size="20">为玩家和 AI Agent 提供稳定、</text>
      <text x="28" y="202" fill="#8B949E" font-size="20">可解释的结构化输出。</text>
      <text x="28" y="266" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">TypeScript · CLI</text>
      <text x="28" y="291" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">Graph Search</text>
    </g>

    <g transform="translate(414 8) rotate(.5 184 154)">
      <rect width="372" height="308" rx="16" fill="url(#card)" stroke="#30363D" />
      <rect x="0" y="0" width="372" height="5" rx="3" fill="#55D6BE" />
      <text x="28" y="50" fill="#58A6FF" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">kimiusage</text>
      <text x="28" y="98" fill="#F0F6FC" font-size="27" font-weight="700">本地用量报告</text>
      <text x="28" y="140" fill="#8B949E" font-size="20">解析本地 Kimi Code 会话记录，</text>
      <text x="28" y="171" fill="#8B949E" font-size="20">不上传数据，生成 Token 与</text>
      <text x="28" y="202" fill="#8B949E" font-size="20">成本聚合报告。</text>
      <text x="28" y="266" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">JavaScript · Local Data</text>
      <text x="28" y="291" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">CLI</text>
    </g>

    <g transform="translate(810 18) rotate(.8 184 154)">
      <rect width="372" height="308" rx="16" fill="url(#card)" stroke="#30363D" />
      <rect x="0" y="0" width="372" height="5" rx="3" fill="#F3AD4C" />
      <text x="28" y="50" fill="#58A6FF" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">Mineradio</text>
      <text x="28" y="98" fill="#F0F6FC" font-size="27" font-weight="700">沉浸式音乐体验</text>
      <text x="28" y="140" fill="#8B949E" font-size="20">推进 macOS 适配、测试护栏，</text>
      <text x="28" y="171" fill="#8B949E" font-size="20">并对大型 Electron 模块进行</text>
      <text x="28" y="202" fill="#8B949E" font-size="20">渐进式架构拆分。</text>
      <text x="28" y="266" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">Electron · Testing</text>
      <text x="28" y="291" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">Architecture</text>
    </g>
  </g>
</svg>
```

- [ ] **Step 3: 验证画廊 SVG 的结构、安全边界与文字尺寸**

Run:

```bash
xmllint --noout assets/readme/project-gallery.svg
for project in palbreed kimiusage Mineradio; do rg -q "$project" assets/readme/project-gallery.svg; done
if rg -n '<script|foreignObject|href="https?://|@import' assets/readme/project-gallery.svg; then exit 1; fi
test "$(rg -o 'font-size="[0-9]+' assets/readme/project-gallery.svg | cut -d'"' -f2 | sort -n | head -1)" -ge 18
```

Expected: XML 与内容检查通过，最小字号为 `18`，安全扫描无匹配。

- [ ] **Step 4: 提交项目画廊**

```bash
git add assets/readme/project-gallery.svg
git commit -m "feat: add GitHub profile project gallery"
```

Expected: 提交只包含 `project-gallery.svg`。

---

### Task 3: 无外框开源轨迹

**Files:**
- Create: `assets/readme/open-source-trace.svg`

**Interfaces:**
- Consumes: 已确认的 B 纵向轨迹与 C 卡片层级，以及四个固定上游仓库。
- Produces: `1200 × 820` 的透明背景 SVG；Task 4 在其后提供四个文本链接。

- [ ] **Step 1: 运行开源轨迹资产缺失检查，确认当前基线失败**

Run:

```bash
test -f assets/readme/open-source-trace.svg
```

Expected: 退出码为 `1`。

- [ ] **Step 2: 创建无外框开源轨迹 SVG**

Create `assets/readme/open-source-trace.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="820" viewBox="0 0 1200 820" role="img" aria-labelledby="title desc">
  <title id="title">Yearth 的开源参与轨迹</title>
  <desc id="desc">纵向轨迹串联 Vercel Labs Skills、MoonshotAI Kimi Code、cosmtrek Mindwalk 与 yusukebe ax 四张仓库卡片</desc>
  <defs>
    <linearGradient id="trace" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#55D6BE" /><stop offset=".52" stop-color="#58A6FF" /><stop offset="1" stop-color="#F3AD4C" /></linearGradient>
    <linearGradient id="card" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#161B22" /><stop offset="1" stop-color="#111820" /></linearGradient>
  </defs>

  <rect x="78" y="54" width="3" height="712" rx="2" fill="url(#trace)" />

  <g font-family="-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif">
    <g transform="translate(0 16)">
      <rect x="46" y="48" width="68" height="68" rx="18" fill="#0D1117" stroke="#30363D" stroke-width="2" />
      <text x="80" y="91" text-anchor="middle" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">V</text>
      <rect x="150" y="10" width="1020" height="168" rx="16" fill="url(#card)" stroke="#30363D" />
      <text x="186" y="58" fill="#F0F6FC" font-size="30" font-weight="700">Vercel Labs / Skills</text>
      <text x="186" y="91" fill="#8B949E" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="19">vercel-labs/skills</text>
      <text x="186" y="137" fill="#8B949E" font-size="22">面向 Coding Agent 的开放技能生态。</text>
      <rect x="1000" y="40" width="132" height="42" rx="21" fill="#0D1117" stroke="#30363D" />
      <text x="1066" y="67" text-anchor="middle" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">agent skills</text>
    </g>

    <g transform="translate(0 216)">
      <rect x="46" y="48" width="68" height="68" rx="18" fill="#0D1117" stroke="#30363D" stroke-width="2" />
      <text x="80" y="91" text-anchor="middle" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">K</text>
      <rect x="150" y="10" width="1020" height="168" rx="16" fill="url(#card)" stroke="#30363D" />
      <text x="186" y="58" fill="#F0F6FC" font-size="30" font-weight="700">MoonshotAI / Kimi Code</text>
      <text x="186" y="91" fill="#8B949E" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="19">MoonshotAI/kimi-code</text>
      <text x="186" y="137" fill="#8B949E" font-size="22">下一代 Agentic Coding 命令行工具。</text>
      <rect x="1022" y="40" width="110" height="42" rx="21" fill="#0D1117" stroke="#30363D" />
      <text x="1077" y="67" text-anchor="middle" fill="#55D6BE" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">agent cli</text>
    </g>

    <g transform="translate(0 416)">
      <rect x="46" y="48" width="68" height="68" rx="18" fill="#0D1117" stroke="#30363D" stroke-width="2" />
      <text x="80" y="91" text-anchor="middle" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">M</text>
      <rect x="150" y="10" width="1020" height="168" rx="16" fill="url(#card)" stroke="#30363D" />
      <text x="186" y="58" fill="#F0F6FC" font-size="30" font-weight="700">cosmtrek / Mindwalk</text>
      <text x="186" y="91" fill="#8B949E" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="19">cosmtrek/mindwalk</text>
      <text x="186" y="137" fill="#8B949E" font-size="22">将 Coding Agent 会话映射为可探索的代码世界。</text>
      <rect x="990" y="40" width="142" height="42" rx="21" fill="#0D1117" stroke="#30363D" />
      <text x="1061" y="67" text-anchor="middle" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">visualization</text>
    </g>

    <g transform="translate(0 616)">
      <rect x="46" y="48" width="68" height="68" rx="18" fill="#0D1117" stroke="#30363D" stroke-width="2" />
      <text x="80" y="91" text-anchor="middle" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="24" font-weight="700">A</text>
      <rect x="150" y="10" width="1020" height="168" rx="16" fill="url(#card)" stroke="#30363D" />
      <text x="186" y="58" fill="#F0F6FC" font-size="30" font-weight="700">yusukebe / ax</text>
      <text x="186" y="91" fill="#8B949E" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="19">yusukebe/ax</text>
      <text x="186" y="137" fill="#8B949E" font-size="22">为 AI 时代重新设计的 curl 风格工具。</text>
      <rect x="1028" y="40" width="104" height="42" rx="21" fill="#0D1117" stroke="#30363D" />
      <text x="1080" y="67" text-anchor="middle" fill="#F3AD4C" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18">http cli</text>
    </g>
  </g>
</svg>
```

- [ ] **Step 3: 验证轨迹内容与禁止元素**

Run:

```bash
xmllint --noout assets/readme/open-source-trace.svg
for repo in 'Vercel Labs / Skills' 'MoonshotAI / Kimi Code' 'cosmtrek / Mindwalk' 'yusukebe / ax'; do rg -q "$repo" assets/readme/open-source-trace.svg; done
if rg -n 'SELECTED REPOSITORIES|open-source/trace|build → verify|时间轴负责|卡片负责|动态数字|<script|foreignObject|href="https?://|@import' assets/readme/open-source-trace.svg; then exit 1; fi
test "$(rg -o 'font-size="[0-9]+' assets/readme/open-source-trace.svg | cut -d'"' -f2 | sort -n | head -1)" -ge 18
```

Expected: XML、四仓库和最小字号检查通过；禁止元素扫描无匹配。

- [ ] **Step 4: 提交开源轨迹**

```bash
git add assets/readme/open-source-trace.svg
git commit -m "feat: add GitHub profile open source trace"
```

Expected: 提交只包含 `open-source-trace.svg`。

---

### Task 4: 完整 README 编排

**Files:**
- Modify: `README.md`
- Modify: `docs/superpowers/specs/2026-07-22-github-profile-design.md:4`

**Interfaces:**
- Consumes: Tasks 1–3 产生的 `profile-hero.png`、`project-gallery.svg` 与 `open-source-trace.svg`。
- Produces: 完整 Profile README；图片外保留三个个人作品和四个上游仓库链接。

- [ ] **Step 1: 运行新版编排基线检查，确认当前版本失败**

Run:

```bash
rg -q 'project-gallery.svg' README.md && rg -q 'open-source-trace.svg' README.md
```

Expected: 退出码为 `1`。

- [ ] **Step 2: 用完整画廊结构替换 README**

Replace `README.md` with:

```markdown
<p align="center">
  <img src="./assets/readme/profile-hero.png" width="100%" alt="初心 Yearth — 前端与产品工程师，展示 palbreed、kimiusage 和 Mineradio 三件作品" />
</p>

## 我的作品

<p align="center">
  <img src="./assets/readme/project-gallery.svg" width="100%" alt="palbreed、kimiusage 和 Mineradio 三个个人作品的画廊卡片" />
</p>

<p align="center">
  <a href="https://github.com/yearth/palbreed">palbreed</a> ·
  <a href="https://github.com/yearth/kimiusage">kimiusage</a> ·
  <a href="https://github.com/yearth/Mineradio">Mineradio</a>
</p>

## 开源参与

持续参与 AI Agent、CLI 与开发者工具项目。

<p align="center">
  <img src="./assets/readme/open-source-trace.svg" width="100%" alt="开源参与轨迹：Vercel Labs Skills、MoonshotAI Kimi Code、cosmtrek Mindwalk 与 yusukebe ax" />
</p>

<p align="center">
  <a href="https://github.com/vercel-labs/skills">Vercel Labs / Skills</a> ·
  <a href="https://github.com/MoonshotAI/kimi-code">MoonshotAI / Kimi Code</a> ·
  <a href="https://github.com/cosmtrek/mindwalk">cosmtrek / Mindwalk</a> ·
  <a href="https://github.com/yusukebe/ax">yusukebe / ax</a>
</p>
```

- [ ] **Step 3: 更新规格状态**

Replace line 4 in `docs/superpowers/specs/2026-07-22-github-profile-design.md` with:

```markdown
状态：方案 C 画廊版已完成本地实现，等待视觉验收
```

- [ ] **Step 4: 验证 README 链接、图片与边界**

Run:

```bash
test "$(rg -o 'https://github.com/' README.md | wc -l | tr -d ' ')" -eq 7
for asset in profile-hero.png project-gallery.svg open-source-trace.svg; do rg -q "assets/readme/$asset" README.md; done
if rg -n 'PR 数量|合并数量|评审状态|GitHub Stats|访客计数|mailto:|SELECTED REPOSITORIES|open-source/trace|build → verify' README.md; then exit 1; fi
for repo in yearth/palbreed yearth/kimiusage yearth/Mineradio vercel-labs/skills MoonshotAI/kimi-code cosmtrek/mindwalk yusukebe/ax; do gh repo view "$repo" --json nameWithOwner >/dev/null; done
python3 /Users/yearthmain/.agents/skills/beautify-github-readme/scripts/audit_readme.py README.md
```

Expected: 七个链接与三个本地图片检查通过；禁止文本无匹配；审计输出 `Local images checked: 3` 和 `OK`。

- [ ] **Step 5: 请求 GitHub Markdown API 验证实际 GFM 解析**

Run:

```bash
PROFILE_MARKDOWN_HTML="$(mktemp)"
gh api markdown --method POST -f mode=gfm -f context=yearth/yearth -f text="$(<README.md)" > "$PROFILE_MARKDOWN_HTML"
rg -q 'assets/readme/profile-hero.png' "$PROFILE_MARKDOWN_HTML"
rg -q 'assets/readme/project-gallery.svg' "$PROFILE_MARKDOWN_HTML"
rg -q 'assets/readme/open-source-trace.svg' "$PROFILE_MARKDOWN_HTML"
rg -q 'yearth/palbreed' "$PROFILE_MARKDOWN_HTML"
rg -q 'vercel-labs/skills' "$PROFILE_MARKDOWN_HTML"
trash "$PROFILE_MARKDOWN_HTML"
```

Expected: GitHub API 成功返回 HTML，三张图片与两类代表链接均存在。

- [ ] **Step 6: 提交完整 README 编排**

```bash
git add README.md docs/superpowers/specs/2026-07-22-github-profile-design.md
git commit -m "feat: compose GitHub profile gallery"
```

Expected: 提交只包含 README 与规格状态更新。

---

### Task 5: 宽窄屏视觉验收与本地交付

**Files:**
- Verify: `README.md`
- Verify: `assets/readme/profile-hero.svg`
- Verify: `assets/readme/profile-hero.png`
- Verify: `assets/readme/project-gallery.svg`
- Verify: `assets/readme/open-source-trace.svg`

**Interfaces:**
- Consumes: Tasks 1–4 的全部本地产物。
- Produces: 工作区干净、可供用户验收但尚未推送的本地 `main`。

- [ ] **Step 1: 将两个 SVG 渲染成临时 PNG 预览**

Run:

```bash
PROFILE_PREVIEW_DIR='/tmp/yearth-profile-gallery-preview-20260722'
test ! -e "$PROFILE_PREVIEW_DIR"
mkdir -p "$PROFILE_PREVIEW_DIR"
PROFILE_RENDER_DIR="$(mktemp -d)"
npm install --silent --prefix "$PROFILE_RENDER_DIR" @resvg/resvg-js@2.6.2
NODE_PATH="$PROFILE_RENDER_DIR/node_modules" PROFILE_PROJECT_ROOT="$PWD" PROFILE_PREVIEW_ROOT="$PROFILE_PREVIEW_DIR" node <<'NODE'
const fs = require('node:fs')
const path = require('node:path')
const { Resvg } = require('@resvg/resvg-js')

const root = process.env.PROFILE_PROJECT_ROOT
const preview = process.env.PROFILE_PREVIEW_ROOT
for (const name of ['project-gallery', 'open-source-trace']) {
  const svg = fs.readFileSync(path.join(root, `assets/readme/${name}.svg`), 'utf8')
  const renderer = new Resvg(svg, { fitTo: { mode: 'width', value: 1200 }, font: { loadSystemFonts: true } })
  fs.writeFileSync(path.join(preview, `${name}.png`), renderer.render().asPng())
}
NODE
trash "$PROFILE_RENDER_DIR"
printf '%s\n' "$PROFILE_PREVIEW_DIR"
```

Expected: 输出临时预览目录，内含 `project-gallery.png` 与 `open-source-trace.png`。

- [ ] **Step 2: 检查桌面宽度视觉**

依次查看：

- `assets/readme/profile-hero.png`
- `/tmp/yearth-profile-gallery-preview-20260722/project-gallery.png`
- `/tmp/yearth-profile-gallery-preview-20260722/open-source-trace.png`

Expected:

- Hero 的头像、身份文案与三张 artifact 卡片无裁切或意外重叠。
- 项目画廊三张卡片并列，项目名与技术提示清晰。
- 开源轨迹没有外框、标题栏、调试文案或说明卡；四张卡片直接落在透明画布上。

- [ ] **Step 3: 检查 `360px` 窄屏缩放**

Run:

```bash
PROFILE_PREVIEW_DIR='/tmp/yearth-profile-gallery-preview-20260722'
sips -Z 360 assets/readme/profile-hero.png --out "$PROFILE_PREVIEW_DIR/profile-hero-360.png" >/dev/null
sips -Z 360 "$PROFILE_PREVIEW_DIR/project-gallery.png" --out "$PROFILE_PREVIEW_DIR/project-gallery-360.png" >/dev/null
sips -Z 360 "$PROFILE_PREVIEW_DIR/open-source-trace.png" --out "$PROFILE_PREVIEW_DIR/open-source-trace-360.png" >/dev/null
```

Expected:

- Hero 中姓名、主身份与三个项目名仍可辨认。
- 项目画廊与开源轨迹的整体结构仍清楚；细节说明允许降级到 README 中紧邻的文本链接。
- 所有文字无裁切，时间线和卡片不越界。

- [ ] **Step 4: 运行全量静态验收并清理临时预览**

Run:

```bash
PROFILE_PREVIEW_DIR='/tmp/yearth-profile-gallery-preview-20260722'
git diff --check HEAD~4..HEAD
for svg in assets/readme/profile-hero.svg assets/readme/project-gallery.svg assets/readme/open-source-trace.svg; do xmllint --noout "$svg"; done
test "$(stat -f%z assets/readme/profile-hero.png)" -lt 2097152
python3 /Users/yearthmain/.agents/skills/beautify-github-readme/scripts/audit_readme.py README.md
trash "$PROFILE_PREVIEW_DIR"
git status --short
```

Expected: 所有检查退出码为 `0`，审计输出 `OK`，`git status --short` 无输出。

- [ ] **Step 5: 向用户交付完整本地预览**

交付内容必须包含：

- 完整 `README.md` 的本地路径。
- Hero、项目画廊和开源轨迹的内嵌预览。
- 四个实现提交的短 SHA。
- 明确说明公开 Profile 仍是旧版本，尚未推送画廊修订。
- 请求用户做最终视觉验收；只有用户明确同意后才能推送 `origin/main`。
