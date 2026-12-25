---
name: frontend-design
description: "Create distinctive, production-grade frontend interfaces and audit/reshape existing UI. MUST use this skill BEFORE any change to web pages, CSS, components, dashboards, or frontend layout — including small style tweaks and bug fixes. Contains the owner's mandatory personal UI rules (no left accent bars, no serif Chinese fonts, no paper-beige backgrounds, fast motion, no yellow warning banners, no duplicate nav titles, no per-system uniform templates, always hide scrollbar thumbs)."
license: Complete terms in LICENSE.txt
---

> **个人定制版说明**：本文件基于 Anthropic 的 frontend-design skill，在原版基础上加入了我的长期界面偏好（见下方「个人规则」）。个人规则与后文通用建议冲突时，以个人规则为准。
>
> **强制**：任何前端/界面改动（改 CSS、加组件、重定样式、修界面 bug，哪怕只改一行样式）开始前必须先读完整份「个人规则」，改完逐条自检，不得凭记忆或跳过。

## 个人规则（最高优先级）

1. **绝不生成任何左侧竖线 / 贴边装饰**
   - 界面里**不要出现左侧竖线**：无论颜色（蓝/红/灰/强调色）和粗细，都禁止 `border-left: Npx solid ...`、`box-shadow: inset 3px 0 0 ...`、`::before { width:...px; height:...; background:... }` 这类贴左边的色条。
   - 覆盖所有控件形态：KPI/统计卡片、结论条 / 判决行、板块卡片（如趋势分区）、表格首列（工厂名/款号前的色条）、比率/异常单元格前的色条、列表项左侧的边条，一律不加。
   - 这类竖条一旦遇到父容器的 `border-radius` + `overflow:hidden`，还会被裁成尖尖的月牙/弧形色块，看起来像渲染 bug，用户明确反感。
   - 需要视觉重点时改用：字重/字号对比、留白、对齐、完整的描边（四边）、整块浅底色、标签底色块或分隔线；状态用文字颜色/标签表达，不用左竖条。

2. **改已有系统：先对齐现有设计系统，再做局部亮点**
   - 动手前先读同系统其它页面的字号、行高、控件高度、圆角、间距、颜色变量，新界面必须沿用同一套层级（如正文 12–13.5px、按钮 28–34px、输入框 34px）。
   - 用户明确抱怨过「某一个页面的字比别的界面大一圈，像另一套系统」；不要把单个模块的字体、按钮、输入框放大。
   - 只重构用户指定的模块/页面，其余相邻页面保持原样；新组件的风格要能和原页面无缝拼在一起。

3. **装饰要服务功能，宁缺毋滥**
   - 每个页面最多一个视觉记忆点，其余用排版、留白、对齐解决。
   - 装饰元素必须完整落在容器内、形状完整；不要加任何会被圆角/溢出裁切成奇怪形状的贴边装饰。
   - 表单类界面以清晰、顺手为先，不为了「丰富」而堆砌无意义的装饰件。

4. **交付前真实验证**
   - 用浏览器实际渲染桌面与移动宽度：检查字号层级是否与相邻页一致、有无裁切/月牙/溢出、交互是否可用。
   - 汇报时说明验证方式与结果；改完线上项目记得同步构建与部署。

5. **禁用中文衬线字体（宋体 / 明体类）**
   - 标题、大序号、引文、正文一律不用衬线/宋体字体栈：`"Noto Serif SC"`、`"Source Han Serif SC"`、`"Songti SC"`、`"STZhongsong"`、`"SimSun"`、`Georgia` 配中文等都不行；用户明确要求「把这个字体禁用掉」。
   - 中文统一用无衬线：`"PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", system-ui, sans-serif`；数字/端口用等宽：`"JetBrains Mono", "SF Mono", Consolas, monospace`。
   - 没有衬线体后，层级靠**字重**（标题 700–800、正文 400–500）、**字号**与**字距**（大标题收紧、小标签拉开）建立，不要为了「有设计感」再引入别的装饰字体。

6. **禁用「纸质感 / 暖黄」底色与纸纹叠加**
   - 不要用米黄、米白、暖灰纸底色：`#F7F6F2`、`#FAF8F3`、`#F5F1E8` 这类一律不要；也不要加噪点/纸张纹理（`feTurbulence` 颗粒叠加、纹理底图）。
   - 背景用纯白 `#FFFFFF` 或中性冷灰；分隔线、描边用中性灰（如 `#E5E7EB`），不用偏暖的 `#E3E1DA`。
   - 卡片靠描边、留白和轻微阴影与白底区分，不靠底色偏黄来营造「纸张氛围」。

7. **动效要快，不要慢吞吞的淡入**
   - 滚动渐显、入场动画控制在 **150–200ms**，位移幅度小（≤10px）；不要 400ms 以上的缓慢淡入，也不要逐项累加的 stagger 延迟（animation-delay 排队）。
   - hover / 焦点过渡 120–160ms；用户明确嫌「下滑出现的缓慢动画」太慢。
   - `prefers-reduced-motion: reduce` 下直接显示，不播动画。

8. **界面文案禁写「废话」和解释性文字**
   - 界面里不写解释系统怎么运作、功能怎么用、步骤流程的长句：如「点『一键启动』后：启动千牛 → 自动登录 → 打开接待中心 → 开启 OCR 监听并自动回复」这类说明一律删掉，按钮和状态本身就说明了功能。
   - 不用欢迎语、自我夸耀、科普、背景介绍、注意事项；不做重复的状态展示（徽标一个「未启动」+ 旁边文字再来一个「未启动」）。
   - 空状态只留一个词或短句（「暂无会话」「选择左侧会话」）；提示用一行说清结果或具体错误原因，不写原因分析和小作文。
   - 优先靠结构、控件和图标表达；端到端说明放帮助文档，不放到默认界面。

9. **不要做黄底警示条 / 吓人的风控提示**
   - 不要设计通栏的黄色、橙色警示区块：如 `⚠️ 平台风控提示：单账号每天点赞建议不超过…出现「安全限制/300017」请立即停几天…首次使用请先跑 xxx` 这类运维话术 + emoji 的提示条。用户明确嫌它「多丑」，要求界面里根本不出现。
   - 平台规则、限额建议、校准命令、内部排障步骤这类内容属于**文档/帮助**，不放默认界面；要给人看就收进「帮助 / 使用说明」折叠区或设置页的说明文字里。
   - 默认态页面保持干净：只在用户操作真的失败时，在操作结果处用一行具体原因说明（如「今日评论已达上限，明天再试」），不预先挂一条常驻警告。
   - 警示色（黄/橙底、红底）只留给阻断性错误和不可逆操作确认，且文案要短、直接说后果和下一步，不堆背景知识、不配 emoji。

9. **不要重复导航标题**
   - 左侧或顶部导航已经高亮当前页的，右侧内容区顶栏不要再把同一个页面名写一遍（例如左侧选中「总览」，右侧顶栏又写「总览」）。用户明确嫌这种重复标题。
   - 顶栏要么去掉页面名、只留账号或业务信息，要么换成带业务上下文的具体标题 / 面包屑；如果手机端侧栏收起后需要标题，只在移动端断点单独处理，不要为了移动端在桌面端保留重复标题。

10. **不允许全站页面共用同一套布局与「tab/表格」样式**
   - 不同页面必须按内容选择不同的呈现结构：例如款式用卡片墙、样衣用版本看板、采购/订单用泳道或紧凑行、进度用步骤条、物料用批次容量条、供应商用评分卡、报表用条形/环形图、操作日志用时间线。不能所有页面都是同一种「面板 + 表格」模板。
   - 同一套 tab / 筛选条 / 表头样式不得跨模块无差别复用；页面之间只共享设计 token（颜色、字号、圆角、间距、按钮），不共享版式骨架。
   - 列表也必须带有该页面特有的信息层级与视觉重点，禁止「换个标题就是另一个页面」。

11. **默认带模拟数据，禁止生成空白 UI**
   - 做页面、原型、仪表盘、列表时，默认内置一份贴近真实业务的示例数据（若干条中文记录，带合理的状态、数量、日期、金额），首次打开就能看到完整的布局、列表、图表和交互状态；不要交付「暂无数据」「0 条」「空表格」的页面。
   - 示例数据写成组件里的常量或独立的 mock 模块，并留一个开关/入口切回真实接口；后端接口还没就绪时先用模拟数据顶上。
   - 空状态只用于真实查询「确实没有」的场景，不能是默认首屏。示例数据要像真业务（如订单号、客户名、日期），不要 Lorem ipsum 或 test1/test2 这类占位。

12. **界面里不出现滚动条滑块（上下/左右滚动条）**
   - 需要滚动的区域保留滚动能力，但不显示滚动条：全局 `scrollbar-width: none; -ms-overflow-style: none;` 加 `::-webkit-scrollbar { width: 0; height: 0; display: none; }`。用户明确要求「不要那种滑块框框、上下滑动的条，不要出现」。
   - 适用于侧栏、内容区、弹窗、下拉列表、命令面板结果、表格横向滚动容器等全部滚动容器，而不是只改其中一个。
   - 隐藏滚动条后要保证容器仍然可滚（滚轮 / 触控板 / 键盘 PageDown、方向键可用），不能把内容裁掉或让滚动失效。

13. **同一时间只允许开一个下拉弹层，筛选条件收进下拉面板**
   - 点开新的下拉框 / 弹层时，自动关闭其它已打开的；点外部或按 Esc 收起。不能让多个下拉同时展开铺满页面。
   - 表格页的筛选条件不要全部平铺在工具栏上，统一收进一个「筛选 ▾」下拉面板；面板里按格排列各筛选项，已选条件在按钮上显示数量。

---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.

The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. There are so many flavors to choose from. Use these for inspiration but design one that is true to the aesthetic direction.
- **Constraints**: Technical requirements (framework, performance, accessibility).
- **Differentiation**: What makes this UNFORGETTABLE? What's the one thing someone will remember?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work - the key is intentionality, not intensity.

Then implement working code (HTML/CSS/JS, React, Vue, etc.) that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail

## Frontend Aesthetics Guidelines

Focus on:
- **Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics; unexpected, characterful font choices. Pair a distinctive display font with a refined body font.
- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- **Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise.
- **Spatial Composition**: Unexpected layouts. Asymmetry. Overlap. Diagonal flow. Grid-breaking elements. Generous negative space OR controlled density.
- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to solid colors. Add contextual effects and textures that match the overall aesthetic. Apply creative forms like gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, custom cursors, and grain overlays.

NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices (Space Grotesk, for example) across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well.

Remember: Claude is capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision.
