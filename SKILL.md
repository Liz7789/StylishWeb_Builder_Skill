---
name: stylishweb-builder-skill
description: Build, clone, audit, or refine stylish high-fidelity personal, portfolio, brand, landing, and interactive websites from a URL, screenshot, reference site, Figma/image reference, DESIGN.md, or short brief. Use when the user asks to recreate a website, generate a modern website, choose a distinctive visual direction, build a Lusion/Awwwards-style site, create a portfolio/personal site, add WebGL/GSAP/Three.js motion, or improve visual fidelity, responsiveness, accessibility, interaction polish, performance, and shipping quality of a generated website.
---

# StylishWeb_Builder_Skill v2.7（通用版）

> 目标：生成、复刻、审核或优化高品位、高保真、可验证的网站。Lusion.co 式白底、大字号、留白、WebGL 流体/粒子、荧光点缀只是可选方向之一；必须根据用户品牌、参考站、受众和现有代码做取舍。

## 使用原则

- 先读项目再决策：如果已有代码库，先检查框架、路由、样式方案、组件约定、依赖和运行脚本，不要强行切换技术栈。
- 只追问阻塞项：缺少品牌名、关键内容或素材时先用清晰占位和合理默认值继续；最多一次问 3 个关键问题。
- 合法复刻：公开网站只能作为布局、动效、节奏和视觉语言参考。不要复制第三方商标、原文案、付费字体、受版权保护图片或专有素材，除非用户确认拥有使用权。
- 做真实体验：网站第一屏必须是可用成品界面，不做解释型落地页，不在页面内写“如何使用/功能说明/快捷键”等说明文字。
- 视觉资产必须存在：品牌、人物、产品、项目、场景类网站需要真实图片、用户素材、生成图片或高质量占位资源；不要只靠渐变、SVG 装饰或空卡片撑页面。
- 交付必须可运行：实现后启动本地服务或给出可打开的 HTML 路径，并完成桌面和移动端视觉检查。

## 适用输入

| 输入类型 | 执行方式 |
|---|---|
| URL | 用浏览器/截图工具观察页面结构、首屏、动效、响应式和资源；提炼可合法复用的设计模式 |
| 截图/设计图 | 先拆解网格、字体层级、间距、色彩、图像比例和交互状态，再编码 |
| 简短需求 | 先生成信息架构和设计系统，再实现首屏与核心流程 |
| 现有项目 | 优先沿用现有组件库、token、路由、状态管理、图标库和构建工具 |

## 默认技术策略

- 现有项目：沿用项目已有栈；只在确实需要时补依赖。
- 新项目默认：React + TypeScript + Vite + Tailwind CSS。
- 样式：优先使用 Tailwind CSS 默认 spacing、radius、shadow、color token；确实不够再加自定义 token。
- class 逻辑：必须使用 `cn` 工具函数（`clsx` + `tailwind-merge`），不要手写复杂字符串拼接。
- 动效：JavaScript 动画优先使用 `motion/react`；Tailwind 入场和微交互可用 `tw-animate-css`；GSAP 仅用于复杂滚动叙事、时间线、ScrollTrigger、FLIP、SplitText、SVG 或高保真复刻。
- GSAP 参考：复杂 GSAP 任务先参考 [greensock/gsap-skills](https://github.com/greensock/gsap-skills) 中对应 skill，再实现。
- 3D/WebGL：Three.js 或 @react-three/fiber；核心 3D 场景应全屏或无框融入页面，不放进装饰性卡片。
- 图标：优先用现有图标库；新项目默认 `lucide-react`。
- 依赖版本：使用当前稳定版本或项目 lockfile 约束，不把旧版本写死成强制要求。

## 创意方向与差异化

借鉴 [anthropics/skills](https://github.com/anthropics/skills) 的 `frontend-design` 思路：先选清晰审美方向，再写代码。Lusion 风格是默认起点，不是所有项目的终点。

- 每次生成前确定一个明确方向：极简高端、编辑部杂志、技术 SaaS、奢侈品、实验艺术、游戏化、摄影驱动、数据密集、工业工具等。
- 视觉方向必须服务用户业务和受众；不要为了“酷”牺牲可读性、任务效率和品牌识别。
- 避免重复默认组合：不是每个项目都用 Inter、Space Grotesk、紫蓝渐变、玻璃卡片、圆角 icon tile 和三列卡片。
- 如果用户明确要 Lusion/Awwwards 动效，再使用大字号、白底、WebGL 叠加、荧光绿点缀；否则按品牌方向重新选字体、色彩、素材和布局。
- 设计要有一个可记住的主特征，例如独特首屏构图、摄影系统、排版节奏、交互隐喻、滚动叙事或 3D 主视觉。

创意方向决策流程：

1. 先判断站点类型：作品集、品牌官网、产品落地页、SaaS、内容媒体、电商、活动页、工具型应用。
2. 再选视觉语气：克制、锐利、温暖、奢华、实验、技术、 editorial、cinematic、utility-first。
3. 只保留 1 个主记忆点和 1 个辅助记忆点；其余设计服务信息层级和可用性。
4. 用 3-5 个 token 固化方向：主字体、背景策略、强调色、图像规则、动效节奏。
5. 编码后用截图复核：如果看起来像通用模板，回到第 2 步重选方向。

## UI 实现硬约束

组件与可访问性：

- 必须优先使用项目已有组件原语；新建交互原语时优先选择 `Base UI`、`React Aria` 或 `Radix`。
- 同一个交互面内不要混用多个 primitive 系统，例如同一个菜单/弹窗流程里不要混用 Radix 和 React Aria。
- 不手写键盘导航、焦点管理、弹层关闭逻辑，除非用户明确要求。
- 图标按钮必须有 `aria-label`。
- 破坏性或不可逆操作必须使用 `AlertDialog`。
- 错误提示必须显示在触发操作的位置附近，不只放全局 toast。
- 加载状态优先使用结构化 skeleton，而不是只有 spinner。
- 空状态必须提供一个明确下一步动作。
- 不阻止用户在 `input` 或 `textarea` 里粘贴。

Tailwind 与布局：

- 使用 Tailwind 默认尺度优先；自定义值要服务于设计稿或品牌 token。
- 正方形元素优先用 `size-*`，不要重复写 `w-* h-*`。
- 建立固定 z-index scale，例如 `base:0`、`canvas:1`、`content:10`、`header:50`、`modal:100`；不要随意使用任意 `z-[9999]`。
- 固定元素必须处理 `safe-area-inset-*`，尤其是移动端顶部导航、底部操作条和浮动按钮。

排版：

- 标题使用 `text-balance`，正文段落使用 `text-pretty`。
- 数据、价格、计数器、表格数字使用 `tabular-nums`。
- 密集 UI 使用 `truncate` 或 `line-clamp-*`，并确保仍可访问完整内容。
- 除非用户或参考设计明确要求，不修改 Tailwind `tracking-*`。

## 设计参考源优先级

按下面顺序决定视觉系统，越靠前优先级越高：

1. 项目内已有 `DESIGN.md`、设计 token、组件库、品牌规范。
2. 用户提供的 Figma、截图、URL、品牌素材。
3. 用户指定的品牌方向或行业方向。
4. 从 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 选择一个最接近的 `DESIGN.md` 作为参考。
5. 本 Skill 的 Lusion-style 默认系统。

使用 `awesome-design-md` 时：

- 只读取与当前项目最相关的一个 `DESIGN.md`，不要批量加载整库。
- 优先提取 atmosphere、color roles、type scale、component states、layout principles、responsive behavior 和 do/don'ts。
- 如果用户要“像 Apple / Stripe / Linear / Nike / Tesla / Airbnb”这类品牌气质，可用对应 `DESIGN.md` 提炼风格，但不要复制商标、专有文案、受保护图片或品牌资产。
- 如果项目根目录已有 `DESIGN.md`，把它当作最高优先级设计源；本 Skill 只补充实现和 QA 约束。
- 需要生成全新品牌时，只借鉴结构化设计语言，不直接复刻某个商业品牌。

## 个人网站灵感与模板源

当任务是个人网站、作品集、简历页、GitHub 主页延展或 Kenna 类个人品牌站时，可以用这些 GitHub 来源做发现，但不要直接套模板外观。

| 来源 | 适合用途 | 使用边界 |
|---|---|---|
| [portfolio-website topic](https://github.com/topics/portfolio-website) | 大量开源个人网站样本，适合看信息架构和区块组合 | 只做模式扫描；优先看近期维护和真实内容质量 |
| [portfolio-template topic](https://github.com/topics/portfolio-template) | 快速找可改造模板 | 不直接复制视觉；检查维护状态、依赖和许可证 |
| [html-resume topic](https://github.com/topics/html-resume) | HTML 简历/CV 页面和打印版简历结构 | 适合 resume 子页，不适合替代完整个人网站 |
| [awesome-github-profile-readme](https://github.com/abhisheknaiidu/awesome-github-profile-readme) | GitHub 主页装修、个人身份表达、徽章/社交入口灵感 | 适合补充个人品牌，不要把 README 组件生硬搬到网站 |

使用流程：

1. 先确定个人定位：开发者、设计师、研究者、创作者、创始人、顾问或复合身份。
2. 从 topic 或合集里挑 3-5 个结构参考，只提炼导航、区块顺序、项目呈现方式、联系方式。
3. 从 `awesome-github-profile-readme` 提炼“个人身份信号”，例如技术栈、社交入口、开源贡献、动态状态。
4. 如果需要简历页，用 `html-resume` 参考打印友好结构；主网站仍按品牌叙事和项目案例设计。
5. 跳过低星、久未维护或质量不明的合集；优先选高星、近期维护、许可证清晰、内容真实的项目。
6. 最终必须重新生成视觉系统和内容结构，避免模板化。

## 平台文档源

通用网站默认不需要平台 MCP。只有当任务涉及 Apple 生态时，才使用 Apple 官方文档检索源。

适合启用 [kimsungwhee/apple-docs-mcp](https://github.com/kimsungwhee/apple-docs-mcp) 的场景：

- 为 iOS、iPadOS、macOS、watchOS、tvOS、visionOS 应用做官网、下载页、App Store 支持页或技术文档页。
- 网站需要准确描述 SwiftUI、UIKit、AppKit、Foundation、Metal、ARKit、Vision、Core ML 等 Apple API。
- 需要查 Apple 平台兼容性、废弃 API、新 SDK、WWDC session、Swift/Objective-C 示例。
- 做 SwiftUI/macOS/iOS companion app 的 Web 落地页，需要确保技术表述和平台限制准确。

使用规则：

- 只在 Apple 平台开发问题上依赖它；普通 React/Next/Vite/Tailwind 网站问题仍使用项目文档、官方 Web 文档和本 Skill 规则。
- 检索到的 Apple API 信息用于技术准确性，不用于复制 Apple 品牌资产、文案、图标或商业外观。
- “解决 90% 日常开发软件问题”只适合理解为 Apple API/SDK 查询覆盖面较高；不能替代调试、架构设计、跨浏览器 QA、后端、部署或产品设计判断。

## 快速信息采集

只有在无法合理推进时才追问。优先使用以下默认值：

| 信息 | 默认处理 |
|---|---|
| 品牌名缺失 | 用项目名、仓库名或 `Your Name` 占位 |
| 定位缺失 | 根据行业/参考站生成一句清晰定位 |
| 素材缺失 | 使用标注清楚的本地占位或生成资产，代码中标记 `PLACEHOLDER` |
| 颜色缺失 | 默认白底、黑字、荧光绿点缀；如果参考站有明显品牌色，提取并替换 |
| 复刻范围缺失 | 优先实现首屏、导航、核心内容区、项目/案例、联系区和页脚 |

追问模板：

```text
我可以先按默认方案推进。当前只缺 2 个会影响成品的信息：
1. 品牌/个人名称：用于首屏和导航。
2. 参考范围：全站复刻，还是优先首屏 + 核心内容区？

如果你不补充，我会用占位内容先做可运行版本。
```

## 设计系统

先生成可替换 token，再落地组件。不要把 Lusion 配色硬编码到各组件里。

```css
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f7;
  --surface: #ffffff;
  --text-primary: #000000;
  --text-secondary: #333333;
  --text-muted: #666666;
  --accent-primary: #c1ff00;
  --accent-secondary: #0016ec;
  --stroke: #e5e5e5;
  --shadow-soft: 0 18px 60px rgba(0, 0, 0, 0.08);
}
```

字体默认：

- Lusion 方向：标题可用 `Space Grotesk`，正文可用 `Inter`。
- 非 Lusion 方向：优先使用项目已有字体或与行业匹配的 display/body 字体组合；不要把 Inter/System/Space Grotesk 当成所有项目的默认答案。
- 字距：默认 `letter-spacing: 0`；不要用负字距挤压文字；除非用户或参考设计明确要求，不使用 `tracking-*`。
- 字号：使用断点和 `clamp()` 的固定上下限，不直接按 viewport width 无限缩放。

色彩规则：

- 白底黑字是默认，不是限制；用户指定品牌色时直接替换。
- 荧光绿只做焦点、游标、状态点、按钮 hover 或小面积强调；每个视图尽量只保留一个主强调色。
- 不使用渐变，除非用户明确要求或参考站核心视觉依赖渐变；不要使用紫色或多色渐变。
- 不把 glow 当作主要 affordance；按钮、链接和可点击项必须靠形状、文本、图标、状态和对比度表达。
- 避免整页被单一色相支配；大面积背景以白、浅灰、图像和真实内容建立层次。

## 页面结构

优先生成这些区块，缺失内容用占位：

```text
src/
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── CursorSpotlight.tsx
│   │   ├── FadeIn.tsx
│   │   └── WebGLCanvas.tsx
│   └── sections/
│       ├── Navbar.tsx
│       ├── HeroSection.tsx
│       ├── MarqueeSection.tsx
│       ├── AboutSection.tsx
│       ├── ServicesSection.tsx
│       ├── ProjectsSection.tsx
│       ├── ContactSection.tsx
│       └── Footer.tsx
├── styles/
├── App.tsx
└── main.tsx
```

组件边界：

- 区块组件负责布局和数据映射。
- UI 组件负责可复用交互和视觉状态。
- WebGL/Canvas 组件独立封装，避免和正文内容耦合。
- 不做无意义的深层嵌套；只有当复用或状态隔离明确时才拆组件。

## 布局防错位规范

Header / Navbar：

- 使用 `fixed top-0 left-0 right-0 z-50`。
- 高度稳定：`h-16 md:h-20`，内部 `display:flex; align-items:center`。
- 固定导航必须处理安全区：顶部用 `padding-top: env(safe-area-inset-top)` 或等价 Tailwind/CSS。
- 首屏高度不要用 `h-screen`，使用 `min-h-dvh` 或 `h-dvh`，避免移动端浏览器地址栏导致错位。
- 白底时文字必须可读，默认黑字；滚动后加半透明背景、blur 和底边线。
- 移动端菜单使用右侧抽屉或紧凑下拉；宽度用 `min(320px, calc(100vw - 32px))`。

图片和媒体：

- 所有图片容器必须有 `aspect-ratio`、固定高度或明确 grid 尺寸。
- 图片使用 `object-fit: cover`，必要时设置 `object-position`。
- 圆角容器必须 `overflow: hidden`。
- 懒加载图片要有稳定占位，避免 CLS。

文字：

- 标题和按钮文字必须在移动端完整可见。
- 长词、邮箱、URL 使用 `overflow-wrap: anywhere`。
- 卡片、面板、侧栏内不要使用英雄级字号。
- 不让文字压住图片、按钮、导航或下一段内容。

卡片和分区：

- 不把页面大区块做成漂浮卡片。
- 不把卡片嵌套在卡片里。
- 卡片圆角默认不超过 8px，除非现有设计系统另有规定。

## WebGL / 3D / 动效

WebGL 是体验层，不是遮挡层：

```text
z-index 0  白色或浅色底
z-index 1  WebGL canvas，pointer-events: none
z-index 10 内容层
z-index 50 导航和浮层
```

规则：

- 不默认添加复杂动画；只有用户要求 Lusion/动态/WebGL/高保真复刻，或参考站本身依赖动效时才加入。
- 白底叠加默认 `opacity: 0.12-0.25`；移动端降到 `0.06-0.12` 或按性能关闭。
- 3D 材质用代码生成：`MeshPhysicalMaterial`、`MeshStandardMaterial`、`MeshBasicMaterial`。
- 不用 AI 生成图或带水印图片做 3D 纹理。
- 粒子桌面端通常不超过 2000，移动端不超过 500。
- 动效只动画 compositor props：`transform` 和 `opacity`。
- 不动画布局属性：`width`、`height`、`top`、`left`、`margin`、`padding`。
- 避免动画大面积图片、全屏 surface、large `blur()` 或 `backdrop-filter`。
- 交互反馈动画不超过 200ms；入场动画优先使用 `ease-out`。
- 不引入自定义 easing curve，除非用户明确要求或参考站必须复刻。
- 循环动画离屏时必须暂停；不要长期占用渲染资源。
- `will-change` 只在活跃动画期间使用，不要常驻。
- 动效优先服务滚动节奏和焦点引导，避免持续抢注意力。
- 遵守 `prefers-reduced-motion`，为减少动效用户降级。

GSAP 实现规则：

- 先判断是否真的需要 GSAP：简单 hover、fade、accordion、modal 动画用 CSS、Tailwind 或 `motion/react` 即可。
- 需要 ScrollTrigger、pinning、scrub、复杂 timeline、SVG morph、FLIP、SplitText、Draggable 等能力时使用 GSAP。
- React 项目优先使用 `@gsap/react` 的 `useGSAP`，用 ref scope 限定选择器并在卸载时自动 cleanup。
- 插件注册只做一次，例如 `gsap.registerPlugin(ScrollTrigger, useGSAP)`。
- timeline 优先于多段 delay 串联；ScrollTrigger 挂在 timeline 或顶层 tween 上，布局变化后调用 `ScrollTrigger.refresh()`。
- 避免全局 selector 污染；不要在 React render 阶段创建 tween。
- 如果任务涉及 GSAP 细节，先查看 `greensock/gsap-skills` 的相关目录：`gsap-core`、`gsap-react`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance`。

BGM：

- 默认不加背景音乐。
- 只有用户明确要求时才加入；必须默认静音，并由用户点击后播放。
- 使用文件音频时提供 MP3/OGG 兜底；生成式音频用 Web Audio API，音量极低且可关闭。

## 实现流程

1. 读取上下文：检查文件结构、依赖、样式方案、已有组件和运行命令。
2. 拆解参考：记录首屏构图、网格、字体层级、颜色、素材、动效、响应式变化；如需品牌方向，选择一个相关 `DESIGN.md` 辅助提炼。
3. 建 token：把颜色、字体、间距、圆角、阴影、z-index 先抽成变量。
4. 分批实现：先导航和首屏，再内容区，再项目/联系/页脚，最后补动效和 3D。
5. 运行验证：启动 dev server，修复构建、类型、lint 或运行时错误。
6. 视觉 QA：用桌面和移动端截图检查空白、重叠、错位、不可读、canvas 黑屏和横向滚动。
7. 性能检查：限制大图、粒子数量和滚动监听；避免无意义重渲染；不要用 `useEffect` 表达可由 render logic 推导的状态。

## 审核与上线质检

用 [pbakaus/impeccable](https://github.com/pbakaus/impeccable) 作为设计审核和反 AI 味参考。它是一个前端设计 skill/命令集合，包含 `audit`、`critique`、`polish`、`harden`、`typeset`、`layout`、`adapt` 等命令思路，以及可检测的设计反模式。不要整包复制进本 Skill；只借鉴它的审核维度和优先级。

审核分三类：

- `critique`：看 UX 和视觉表达，包括层级、清晰度、情绪、品牌一致性、是否像模板站。
- `audit`：看可测量实现质量，包括 a11y、性能、响应式、theming、反模式。
- `polish`：上线前最后一遍，修正细节、对齐设计系统、删掉多余装饰。

Impeccable-style audit：

- 评分 5 个维度，每项 0-4，总分 20：Accessibility、Performance、Theming、Responsive Design、Anti-Patterns。
- Anti-Patterns 必须优先判断：是否有明显 AI 生成感，例如紫蓝渐变、渐变文字、嵌套卡片、灰字压在彩色背景、通用 Inter SaaS 模板、圆角图标块堆在标题上方、无意义 hero metrics。
- 每个问题标 P0-P3：P0 阻塞、P1 发布前必须修、P2 下一轮修、P3 有时间再 polish。
- 审核阶段先报告问题，不直接大改；修复阶段按 P0/P1/P2 顺序处理。
- 如果项目已安装 Impeccable CLI/skill，可运行其 deterministic anti-pattern 检查；没有安装时也按上述维度手工审查。

## 可执行验证工具链

如果项目已有测试/QA 工具，优先沿用。没有时按风险选择最小工具组合：

- 视觉与响应式：用 [microsoft/playwright](https://github.com/microsoft/playwright) 跑桌面、平板、移动端截图；检查首屏、导航、主要区块、弹层、表单、横向滚动和 canvas 非空。
- 性能与最佳实践：用 [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse) 检查性能、SEO、可访问性、best practices；重点看 LCP、CLS、图片、JS 体积和主线程阻塞。
- 无障碍：用 [dequelabs/axe-core](https://github.com/dequelabs/axe-core) 或现有 a11y 测试工具检查 ARIA、表单 label、颜色对比度、landmark、键盘可达性。
- 组件体系：复杂项目用 [storybookjs/storybook](https://github.com/storybookjs/storybook) 记录核心组件状态；简单落地页不强制加 Storybook。
- 新建组件：若项目兼容，优先借鉴 [shadcn-ui/ui](https://github.com/shadcn-ui/ui) 的可访问组件结构和代码分发方式；仍需匹配项目设计 token，不直接套默认外观。
- 平滑滚动：Awwwards/Lusion 式滚动体验可考虑 [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis)，但不要破坏原生滚动、锚点、键盘导航和 `prefers-reduced-motion`。

最低验证门槛：

- 至少检查两个 viewport：`1440x900` 和 `390x844`。
- 有 WebGL/Canvas 时必须做像素或截图检查，确认不是空白/黑屏。
- 表单、菜单、弹层、按钮必须用键盘走一遍。
- 修复所有 P0/P1，再交付。

验证矩阵：

| 场景 | 最低验证 | 追加验证 |
|---|---|---|
| 静态落地页 | Playwright 截图 + 移动端检查 | Lighthouse |
| 表单/弹层/菜单 | 键盘路径 + focus 状态 | axe-core |
| WebGL/Canvas | 截图 + 非空像素检查 | 移动端性能检查 |
| 复杂组件库 | Storybook 记录状态 | 视觉回归 |
| Awwwards 滚动叙事 | Playwright 滚动截图 | Lighthouse + reduced-motion |

## Agentation Visual Feedback

Use Agentation when the target website project already has the Agentation toolbar installed, or when the user asks for browser-based visual feedback edits.

Agentation has two parts:

- Codex MCP server: `agentation`, commonly configured as `npx -y agentation-mcp server`.
- Project toolbar package: `agentation`, installed inside the target website project with `npm install agentation`.

Use Agentation for pixel-level and element-level design refinement, especially when the user wants to point at UI elements in the browser, leave visual comments, request spacing/color/typography/layout adjustments, or review responsive behavior.

Workflow:

1. Ensure the `agentation` MCP server is available in Codex.
2. If the website project does not already include the toolbar, add the `agentation` package to the project and mount it only in development mode.
3. Start the website dev server.
4. Ask the user to open the local site, use the Agentation toolbar to select elements, and leave comments.
5. Read Agentation feedback through the MCP server.
6. Translate each visual comment into concrete code changes after inspecting the owning component and CSS.
7. Re-run the site and verify affected states with browser screenshots when possible.
8. Keep Agentation code development-only and do not ship the toolbar in production builds.

Implementation rules:

- Never intentionally add Agentation to production bundles.
- Prefer a framework-native dev-only mount point, such as a client-only component in Next.js or a dev-only wrapper in Vite/React.
- Treat Agentation comments as design review input, not final code instructions.
- Preserve the site's existing design system, spacing scale, typography tokens, and component patterns unless the feedback explicitly asks to change them.
- When multiple visual comments conflict, ask the user which direction to prioritize before broad changes.
- See `references/visual-feedback-agentation.md` when adding Agentation to a project.

## 工程化整理建议

工程化整理是把一个越来越长的 Skill 拆成可维护、可复用、按需加载的结构。目标不是“文档更多”，而是让 Codex 触发 Skill 时只加载核心流程，遇到具体任务时再读对应参考资料。

建议安装结构：

```text
~/.codex/skills/stylishweb-builder-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── creative-direction.md
│   ├── design-sources.md
│   ├── personal-website-sources.md
│   ├── motion-gsap-webgl.md
│   ├── qa-audit.md
│   ├── visual-feedback-agentation.md
│   └── implementation-patterns.md
└── assets/
    └── starter-template/
```

拆分规则：

- `SKILL.md` 保留 80% 高频路径：何时用、先读项目、设计源优先级、实现流程、交付门槛。
- `references/creative-direction.md` 放审美方向、行业风格、字体/素材选择。
- `references/design-sources.md` 放 `DESIGN.md`、awesome-design-md、版权边界。
- `references/personal-website-sources.md` 放个人网站、作品集、简历和 GitHub profile 灵感源。
- `references/motion-gsap-webgl.md` 放 GSAP、Three.js、Lenis、WebGL 性能细节。
- `references/qa-audit.md` 放 Impeccable audit、Playwright、Lighthouse、axe-core、截图检查。
- `references/visual-feedback-agentation.md` 放 Agentation MCP、项目 toolbar、开发期挂载和反馈处理流程。
- `assets/starter-template/` 只放真正会复制到项目里的模板；不要放说明性文档。
- 当 `SKILL.md` 超过约 300-400 行，优先拆 reference，而不是继续塞进主文件。

## 交付检查清单

- [ ] 本地可运行，用户能打开 URL 或 HTML 文件。
- [ ] 首屏明确表达品牌/人物/产品，不只是装饰背景。
- [ ] 导航 fixed 且不遮挡内容。
- [ ] 所有图片和媒体有稳定尺寸。
- [ ] 桌面和移动端无横向滚动、文字溢出和元素重叠。
- [ ] 交互控件有 hover/focus/active/disabled 状态。
- [ ] 图标按钮有 `aria-label`，破坏性操作使用 `AlertDialog`。
- [ ] 错误、加载、空状态都在对应交互位置内处理。
- [ ] WebGL/canvas 非空白、非黑屏、不卡顿、不挡文字。
- [ ] 动画只使用 `transform` / `opacity`，交互反馈不超过 200ms。
- [ ] 固定元素处理 safe area，首屏使用 `dvh` 而不是 `screen`。
- [ ] 对比度达到 WCAG AA；正文文字清晰可读。
- [ ] `prefers-reduced-motion` 有降级处理。
- [ ] 没有复制第三方受保护素材，除非用户确认授权。
- [ ] 完成 Impeccable-style audit：a11y、性能、theming、响应式、反 AI 设计模式，总分至少达到 14/20；低于 14/20 先修 P0/P1。
- [ ] 至少完成 Playwright 风格的桌面/移动端截图检查；高风险页面再补 Lighthouse 和 axe-core。

## GitHub 高星参考链接

以下项目在 2026-05-26 通过 GitHub API 核对过星标数。它们不是必须依赖，而是用于借鉴工作流、架构、提示词和视觉 QA 思路。

| 项目 | 星标 | 适合借鉴 |
|---|---:|---|
| [anthropics/skills](https://github.com/anthropics/skills) | 141.1k | 官方 Agent Skills 集合；`frontend-design` 可借鉴去模板味和创意方向选择 |
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 115.0k | 可访问组件结构、组件分发和现代 React/Tailwind 组合 |
| [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | 95.1k | Tailwind 默认 token、utility-first 样式系统 |
| [storybookjs/storybook](https://github.com/storybookjs/storybook) | 90.1k | 组件隔离开发、状态文档和视觉回归入口 |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 89.5k | 浏览器自动化、响应式截图、交互和视觉 QA |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 84.3k | 品牌级 `DESIGN.md` 设计系统集合，用于提炼视觉语言和组件规范 |
| [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code) | 72.7k | 截图转 HTML/Tailwind/React/Vue 的拆解与生成流程 |
| [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | 30.9k | React 中组织 Three.js 场景、相机、材质和渲染循环 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 30.3k | 设计审核、反 AI 味、a11y/性能/响应式/theming 质检和 polish 命令体系 |
| [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse) | 30.2k | 性能、SEO、a11y 和 best practices 自动审计 |
| [abhisheknaiidu/awesome-github-profile-readme](https://github.com/abhisheknaiidu/awesome-github-profile-readme) | 30.1k | GitHub profile README 灵感，适合个人品牌信号和社交入口设计 |
| [firecrawl/open-lovable](https://github.com/firecrawl/open-lovable) | 26.5k | URL 复刻为现代 React app 的端到端流程 |
| [onlook-dev/onlook](https://github.com/onlook-dev/onlook) | 25.8k | React 可视化编辑、AI 辅助设计修改 |
| [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | 22.8k | 一致的开源图标体系 |
| [dyad-sh/dyad](https://github.com/dyad-sh/dyad) | 20.4k | 本地开源 AI app builder 的项目组织和迭代体验 |
| [stackblitz-labs/bolt.diy](https://github.com/stackblitz-labs/bolt.diy) | 19.4k | Prompt-run-edit-deploy 一体化 Web app 生成体验 |
| [radix-ui/primitives](https://github.com/radix-ui/primitives) | 18.9k | 可访问 React primitive，可用于菜单、弹层、选择器等交互 |
| [academicpages/academicpages.github.io](https://github.com/academicpages/academicpages.github.io) | 17.0k | 学术/研究者个人主页信息架构和 GitHub Pages 模板 |
| [emilwallner/Screenshot-to-code](https://github.com/emilwallner/Screenshot-to-code) | 16.5k | 经典设计稿转静态网站方法论 |
| [alshedivat/al-folio](https://github.com/alshedivat/al-folio) | 15.7k | 学术作品集、论文、项目、博客型个人网站结构 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 15.5k | AI coding agent 复刻网站模板与提示词结构 |
| [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) | 13.9k | 高质量平滑滚动体验，适合谨慎用于 scrollytelling |
| [codewithsadee/vcard-personal-portfolio](https://github.com/codewithsadee/vcard-personal-portfolio) | 7.8k | vCard 式个人作品集结构，适合紧凑型个人主页参考 |
| [dequelabs/axe-core](https://github.com/dequelabs/axe-core) | 7.2k | 自动化 Web UI 无障碍检测引擎 |
| [Nutlope/llamacoder](https://github.com/Nutlope/llamacoder) | 6.9k | Artifacts 风格的即时 React 生成体验 |
| [Evavic44/portfolio-ideas](https://github.com/Evavic44/portfolio-ideas) | 6.0k | 作品集创意和区块灵感集合 |
| [RyanFitzgerald/devportfolio](https://github.com/RyanFitzgerald/devportfolio) | 4.9k | Astro/Tailwind 开发者作品集模板参考 |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | 4.7k | GSAP 官方 AI skills，适合复杂时间线、ScrollTrigger、React cleanup 和性能规范 |
| [get-convex/chef](https://github.com/get-convex/chef) | 4.6k | 需要后端能力的 AI app builder 架构 |
| [srcbookdev/srcbook](https://github.com/srcbookdev/srcbook) | 3.4k | TypeScript-first notebook/app builder 开发体验 |
| [WebPraktikos/universal-resume](https://github.com/WebPraktikos/universal-resume) | 1.8k | HTML 简历/CV 模板，适合打印友好的 resume 页面 |
| [kimsungwhee/apple-docs-mcp](https://github.com/kimsungwhee/apple-docs-mcp) | 1.3k | Apple Developer Documentation MCP；适合 SwiftUI/UIKit/WWDC/API 兼容性检索 |

高相关 Codex Skill / 模板参考（星标较低，但类型接近）：

- [Core-Mate/Pixel-Perfect-Web-Replica](https://github.com/Core-Mate/Pixel-Perfect-Web-Replica)：像素级公开网页复刻、资源抓取、视觉 QA 和品牌替换清单。
- [fitoe/DesignToCode](https://github.com/fitoe/DesignToCode)：把分段设计图转成高保真 UnoCSS 页面代码的 Codex skill。

使用这些链接时：

- 参考流程，不直接复制代码。
- 只加载和当前任务有关的 README、examples 或 prompt。
- 如果需要准确星标、API、安装方式或最新能力，先联网核对。

## 常见问题处理

- 用户说“颜色不行”：直接改到用户指定配色，并同步 token、按钮、链接、WebGL 颜色。
- 用户说“太暗/太黑”：提高背景亮度，降低 WebGL opacity，检查文字对比度。
- 用户说“太空”：增加真实内容密度、项目图、案例、指标、客户/作品信息，而不是加装饰。
- 用户说“不像参考站”：重新对齐首屏比例、字体层级、留白、滚动节奏和交互反馈。
- Canvas 黑屏：检查容器尺寸、相机位置、灯光、材质、渲染循环和移动端降级。
- 页面卡顿：减少粒子、纹理、阴影和滚动监听；把重计算移出 render。

## 安装提示

如果要让 Codex 自动发现这个 Skill，把本文件保存为：

```text
~/.codex/skills/stylishweb-builder-skill/SKILL.md
```

并保持顶部 YAML frontmatter 只包含 `name` 和 `description`。

## 版本记录

- v1.0：基于 Lusion.co 复刻经验。
- v2.0：补充错位、水印、BGM、素材占位规范。
- v2.1：通用化，移除个人特定信息。
- v2.2：补齐 Codex Skill frontmatter，改为少追问、先读项目、可验证交付；加入版权边界、WebGL 降级、视觉 QA、高星 GitHub 参考链接。
- v2.3：吸收 CC UI Skills 约束；补充 Tailwind 默认优先、`cn`、可访问组件原语、`h-dvh`、safe area、动画性能、排版和空/错/加载状态规则。
- v2.4：补充 `greensock/gsap-skills` 和 `VoltAgent/awesome-design-md` 使用策略；加入 GSAP 官方 skill 读取规则、React cleanup、ScrollTrigger 规范和 `DESIGN.md` 参考源优先级。
- v2.5：补充 `pbakaus/impeccable` 审核思路；加入 critique/audit/polish 分工、20 分质检模型、P0-P3 严重级别和反 AI 设计模式检查。
- v2.6：补充创意方向选择和可执行验证工具链；加入 Playwright、Lighthouse、axe-core、Storybook、shadcn/ui、Lenis、react-three-fiber 等高星参考项目。
- v2.7：重命名为 `StylishWeb_Builder_Skill`；强化创意方向决策流程、验证矩阵和工程化拆分建议。
- v2.8：补充 Apple 平台文档源策略；将 `kimsungwhee/apple-docs-mcp` 作为 Apple 生态条件触发的官方文档检索参考。
- v2.9：补充 Agentation Visual Feedback；加入可视化评论、元素级设计反馈、MCP 读取、开发期 toolbar 挂载和生产构建隔离规则。
- v2.10：补充个人网站灵感与模板源；加入 portfolio topic、portfolio-template、html-resume、awesome-github-profile-readme 和高星个人网站模板参考。
