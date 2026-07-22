# GitHub Profile README 设计规格

日期：2026-07-22  
状态：方案 C 画廊版修订已确认，等待书面规格审阅

## 1. 目标

为 GitHub 用户 `yearth` 设计一份中文版 Profile README，用于求职场景中的公开技术履历展示。

Profile 的主身份是：

> 前端 / 产品工程师，AI 工具与开源贡献是差异化能力。

访问者应在十秒内理解三件事：

1. Yearth 的主业是前端与产品工程。
2. Yearth 能独立完成具有真实输出的开发者工具和个人作品。
3. Yearth 持续参与具有公开影响力的 AI Agent、CLI 与开发者工具项目。

## 2. 受众与边界

### 主要受众

- 技术招聘者。
- 前端、全栈、AI 应用与开发者工具方向的用人经理。
- 评估开源协作能力的工程师和维护者。

### 明确边界

- 中文为主，不做中英文逐段重复。
- 不公开邮箱、在线简历或其他求职联系方式。
- 不展示 PR 数量、合并数量、评审状态、贡献排行榜或其他需要持续维护的动态数字。
- 不使用 GitHub Stats 等远程统计卡片。
- 不使用动态 GIF、远程字体或依赖第三方服务的视觉资源。
- 不把 Profile 写成公司经历或传统时间线简历。

## 3. 内容故事

### Audience

希望快速判断候选人能力边界与公开工程证据的技术招聘者和工程负责人。

### One-sentence value

关注复杂交互、工程正确性与真实用户体验，也持续参与 AI Agent 与开发者工具的开源建设。

### Primary proof

- 独立作品：`palbreed`、`kimiusage`、`Mineradio`。
- 开源参与：`Vercel Labs / Skills`、`MoonshotAI / Kimi Code`、`cosmtrek / Mindwalk`、`yusukebe / ax`。

### First successful action

访问者从 Hero 识别定位后，可以立即进入任意个人作品或上游项目查看公开代码与贡献记录。

### Visual theme

克制的技术作品集：深色 GitHub 画布、终端节奏、少量暖色支线提示，以及来自真实项目的输出卡片。

## 4. 信息结构

README 按以下顺序组织：

1. **Hero**：头像、姓名、职业定位、一句价值描述、三个项目输出样本组成的 artifact wall。
2. **我的作品**：三张并列的作品卡片组成项目画廊，并保留可点击的文本链接。
3. **开源参与**：B × C 混合结构，用纵向轨迹串联四张分层仓库卡片。

不添加目录、长篇自传、技能图标墙、访客计数器或贡献统计。

## 5. Hero 设计

### 内容

Hero 保留头像，以增强个人识别度。GitHub 页面自带头像可能在桌面端重复出现，这是经过确认的取舍。

固定文案：

```text
FRONTEND × OPEN SOURCE × AI TOOLS

初心 Yearth
前端 / 产品工程师 · AI 工具与开源贡献者

关注复杂交互、工程正确性与真实用户体验，
也持续参与 AI Agent 与开发者工具的开源建设。
```

Hero 中放置三个真实项目样本：

- `palbreed`：离线最短配种路线，突出 `CLI × AI Skill`。
- `kimiusage`：本地用量报告，突出 `offline × private`。
- `Mineradio`：沉浸式音乐空间，突出 `Electron × macOS`。

三个样本采用轻微错位和低角度旋转，形成作品标本墙。它们是第一屏的主要视觉证据，不使用泛化 AI 装饰。

### 输出形式

- 编辑源：`assets/readme/profile-hero.svg`。
- 本地头像输入：`assets/readme/avatar.png`。
- GitHub 实际嵌入：`assets/readme/profile-hero.png`。

选择 PNG 作为发布格式，是因为 Hero 包含真实头像。SVG 保留为可编辑源，渲染时读取本地头像；GitHub 不需要解析 SVG 内部的远程图片。

Hero 使用 `1200` 单位宽画布，目标高度约 `560–620`，为三张 artifact 卡片保留足够阅读空间。README 以 `width="100%"` 嵌入，并提供能够独立表达用途的 alt 文本。

## 6. “我的作品”区域

“我的作品”使用一张 GitHub-safe SVG 画廊板，在同一视觉平面内并列展示三张作品卡片。画廊板不带模拟浏览器窗口、调试标题或外部大边框。

画廊固定内容：

- `palbreed`：从真实离线数据中搜索最短物种路线，并为玩家和 AI Agent 提供稳定、可解释的结构化输出。技术提示为 `TypeScript · CLI · Graph Search`。
- `kimiusage`：解析本地 Kimi Code 会话记录，在不上传数据的前提下生成 Token 与成本报告。技术提示为 `JavaScript · Local Data · CLI`。
- `Mineradio`：围绕沉浸式音乐体验推进 macOS 适配、测试护栏与大型 Electron 模块的渐进式拆分。技术提示为 `Electron · Testing · Architecture`。

SVG 之后紧跟一行紧凑 Markdown 导航：[`palbreed`](https://github.com/yearth/palbreed) · [`kimiusage`](https://github.com/yearth/kimiusage) · [`Mineradio`](https://github.com/yearth/Mineradio)。这样视觉画廊加载失败或在窄屏上细节缩小时，三个项目仍能独立点击和识别。

## 7. “开源参与”区域

只展示参与过的仓库，不展示 PR 数量、合并状态或正在评审的信息。

该区域采用已确认的 B × C 混合结构：

- B 的纵向轨迹负责阅读顺序，用一条细线串联四个节点。
- C 的卡片层级负责信息表达：完整仓库名最醒目，仓库路径、领域标签与一句上下文逐级弱化。
- 轨迹表达“开源探索路径”，不虚构具体日期，也不暗示仓库之间存在依赖关系。
- 不使用包住整个区域的外部大框、模拟终端标题栏或 `SELECTED REPOSITORIES` 调试式标签。
- 不保留 `$ ls ~/open-source/trace`、`build → verify → contribute` 或三张设计说明卡。

固定顺序：

1. [`Vercel Labs / Skills`](https://github.com/vercel-labs/skills)
2. [`MoonshotAI / Kimi Code`](https://github.com/MoonshotAI/kimi-code)
3. [`cosmtrek / Mindwalk`](https://github.com/cosmtrek/mindwalk)
4. [`yusukebe / ax`](https://github.com/yusukebe/ax)

使用完整的 `Vercel Labs / Skills`，而不是只写 `skills`，以提高项目识别度。

每张轨迹卡片固定包含：

- `Vercel Labs / Skills`：`vercel-labs/skills`，标签 `agent skills`，上下文“面向 Coding Agent 的开放技能生态”。
- `MoonshotAI / Kimi Code`：`MoonshotAI/kimi-code`，标签 `agent cli`，上下文“下一代 Agentic Coding 命令行工具”。
- `cosmtrek / Mindwalk`：`cosmtrek/mindwalk`，标签 `visualization`，上下文“将 Coding Agent 会话映射为可探索的代码世界”。
- `yusukebe / ax`：`yusukebe/ax`，标签 `http cli`，上下文“为 AI 时代重新设计的 curl 风格工具”。

轨迹使用一张无外框、透明背景的 GitHub-safe SVG。SVG 之后保留一行紧凑 Markdown 仓库链接，确保视觉资产加载失败时仍能访问四个上游项目。

## 8. 视觉系统

### Palette

- Background：`#0D1117`
- Surface：`#161B22`
- Foreground：`#F0F6FC`
- Muted：`#8B949E`
- Primary：`#55D6BE`
- Accent：`#F3AD4C`
- Link blue：`#58A6FF`
- Stroke：`#30363D`

### Typography

- 中文与正文：`-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", sans-serif`
- 标签与项目输出：`ui-monospace, SFMono-Regular, Menlo, monospace`
- 姓名为最大字号；职业定位与正文保持明显层级差。

### Shape

- Hero 外层圆角约 `18`。
- 项目样本圆角约 `10–12`。
- 统一使用 `1` 单位描边。
- 采用 `8` 单位间距节奏。

### Motif

- 终端光标和 monospace 标签。
- 来自真实项目的输出卡片。
- 少量青绿色主线与暖黄色“支线任务”提示。

### Composition

头像与身份信息先建立人物识别，三个项目样本随后形成 artifact wall；“我的作品”延续并列画廊，“开源参与”改用纵向轨迹，避免重复第三组方格卡片。视觉密度偏克制，不使用霓虹、发光大脑、技能 Logo 墙或泛化的 AI 装饰。

## 9. GitHub Profile 外围设置建议

Profile README 发布后，建议同步更新 GitHub 资料：

- Name：保留 `初心Yearth`。
- Bio：`前端 / 产品工程师，持续参与 AI Agent 与开发者工具开源项目。`
- Contact：保持为空。

建议置顶六个仓库：

1. `yearth/palbreed`
2. `yearth/kimiusage`
3. `yearth/Mineradio`
4. `yearth/skills`
5. `yearth/kimi-code`
6. `yearth/mindwalk`

`yearth/ax` 继续保留，并在 README 的开源参与区出现，但不占用前六个置顶位。

这些资料与置顶调整属于发布阶段的独立外部操作，实施前需要再次确认。

## 10. 文件结构

当前公开 Profile 仓库为 `yearth/yearth`，本地实现仓库为 `products/github-profile`。

计划文件：

```text
README.md
assets/readme/
├── avatar.png
├── profile-hero.svg
├── profile-hero.png
├── project-gallery.svg
└── open-source-trace.svg
docs/superpowers/specs/
└── 2026-07-22-github-profile-design.md
```

不引入构建框架、前端运行时或第三方统计服务。Hero 因包含头像而发布为 PNG；作品画廊与开源轨迹保持为 GitHub-safe SVG。发布仓库只保留 README、头像快照、可编辑视觉源、发布图片和设计规格。

## 11. 可靠性与降级

- 所有发布资源使用仓库内相对路径。
- 三张视觉资产都提供能独立说明用途的 alt 文本。
- 三个个人作品与四个上游仓库都保留紧凑 Markdown 链接，不依赖图片完成导航。
- 不使用会因服务停机、限流或隐私策略改变而失效的远程卡片。
- 不在 README 中写入需要频繁更新的数字。
- 头像在发布时保存为本地快照，后续更换 GitHub 头像不会导致 Hero 意外变化。

## 12. 验收标准

### 内容

- 第一屏能够识别“前端 / 产品工程师”主身份。
- AI 工具和开源参与是差异化信息，而不是覆盖主身份。
- 三个个人作品都有可点击链接与真实、可验证的描述。
- 四个上游仓库使用准确的完整名称与链接。
- 页面不包含联系方式或动态 PR 数字。

### 视觉

- Hero 在 GitHub 约 `900px` 内容宽度下层级清楚。
- Hero 缩放到 `360px` 宽时，姓名、职业定位和三个作品名称仍可辨认；细节描述由下方 Markdown 链接降级承接。
- 深色 Hero 在 GitHub 浅色和深色页面背景上都有明确边界。
- 头像、文字和三个项目样本不存在裁切或意外重叠。
- 作品画廊在 `900px` 下呈现三张并列卡片，项目名与技术提示清晰。
- 开源轨迹没有外部大框；时间线与四张仓库卡片直接落在页面背景上。
- 开源轨迹不包含模拟终端标题栏、预览说明、调试标签或设计注释。

### 技术

- 所有仓库内相对链接可访问。
- PNG 尺寸与文件大小适合 GitHub README。
- 三个 SVG 源不包含脚本、`foreignObject`、远程字体或远程图片依赖。
- README 在图片不可用时仍保留完整的信息与导航能力。

## 13. 发布边界

当前公开仓库 `yearth/yearth` 保留已发布版本，直到画廊修订通过本地预览与验收。

以下操作都需要单独确认：

- 推送画廊修订到 `yearth/yearth`。
- 修改 GitHub Bio。
- 调整置顶仓库。
