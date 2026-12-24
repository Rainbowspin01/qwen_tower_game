# AGENTS.md —— 千问 AI 开发强约束与工程规范（《榫卯登天》）

> **使用说明**：本文件用于严格约束 **千问（千问 App「千问Go!」/ 千问电脑端「工作模式」）** 在生成与迭代《榫卯登天》代码时的行为边界。开启开发对话前，请将本文件全文投喂给千问，要求其在整个会话期间无条件遵守。

---

## 1. 项目身份与唯一交付物

- **项目名称**：《榫卯登天》（一榫一卯，叠出千年）
- **赛事背景**：Go to build 千问 AI 创造大赛 —— 千问Go! 小应用赛道（游戏向 / 国风数字交互）
- **核心形态**：**单个独立、完整、离线双击即可 100% 满血运行的 `index.html` 文件**（所有 CSS、HTML、内联 SVG、`GAME_DATA`、Web Audio 合成音效与交互引擎 JS 全部内聚于同一文件）。
- **关联权威基准**：
  - 玩法、数值、古建高度刻度与 8 张大木作科普图谱基准见 [需求文档.md](./需求文档.md)
  - 绢本界画色板、构件 DOM 结构、四层天色与演出时间轴见 [UI设计文档.md](./UI设计文档.md)
  - 五段式架构、核心代码模板与三步喂词剧本见 [开发文档.md](./开发文档.md)
  - 立项定位与排期总览见 [项目文档.md](./项目文档.md)

---

## 2. 绝对禁止红线（NEVER DO）

千问在任何一轮代码生成、扩充或修 Bug 中，**严禁触犯以下 8 条红线**：

1. **严禁输出省略号或截断代码（最高优先级红线）**
   - 输出完整 `index.html` 时，**严禁出现 `// ...其余代码保持不变`、`/* 省略之前样式 */`、`<!-- 同上 -->` 等任何省略占位符**，必须每次输出 100% 闭合可运行的完整文件。
2. **严禁引入任何外部网络依赖（Zero External Dependencies）**
   - 禁止引入任何外部 CDN（Tailwind、Three.js、Phaser、Matter.js、Google Fonts、FontAwesome 等）。
   - 禁止引用任何外部图片 URL、外部字体文件或 `.mp3/.wav` 音频链接。
   - 禁止调用 `fetch`、`XMLHttpRequest`、`WebSocket` 或任何外部大模型 API / 后端接口。
3. **严禁使用全屏 Canvas 重绘游戏、3D 引擎或刚体物理引擎**
   - 禁止把塔、按钮与文字画在 `<canvas>` 中（避免手机 DPR 缩放模糊与触摸坐标偏移）。
   - 禁止使用 CSS 3D 立体旋转堆塔或连续刚体碰撞模拟倒塌；必须采用 **逻辑宽 360 的 DOM + CSS `transform`** 2D 立面渲染与纯 CSS 演出动画。
4. **严禁手绘复杂人物/写实古建插画，严禁 Emoji 泛滥**
   - 构件纹样仅使用 CSS 渐变与边框；远山、卷云、塔刹、8 张图谱图标仅使用 4~10 条路径的极简内联 SVG。
   - 全站仅古建刻度提示可用 `🏯` / `☁️`、图谱提示可用 `📖`，按钮与印章一律用纯汉字与极简 SVG。
5. **严禁使用破坏 Chrome 61 / 旧版 WebView 兼容的 CSS 与 JS 语法**
   - **CSS 禁用**：`inset` 简写（改用 `top/right/bottom/left`）、Flex 容器上的 `gap`（改用子项 `margin`；Grid 布局改用 `grid-gap`）、对单层 `linear-gradient` 直接做背景过渡（必须叠 4 个 `.sky-layer` 过渡 `opacity`）。
   - **JS 禁用**：ES2020+ 的可选链 `?.`、空值合并 `??`、`replaceAll`、`Array.prototype.at` 与 `<script type="module">`；必须严格使用 **ES2017 经典 `<script>`**。
6. **严禁伪元素冲突与 JS 逐帧改色**
   - 不得把卯眼、榫头、流光、飞檐全塞进同一个 `.block` 的 `::before / ::after`；必须使用独立语义子元素（`.block-paint` / `.block-sheen` / `.mortise` / `.tenon` / `.eave-wing`）。
   - 白描→青绿敷彩必须通过切换 `.is-sketch` / `.is-inked` 类名驱动 `.block-paint` 的 `opacity: 0 → 1` 完成，禁止 JS 逐帧修改颜色值。
7. **严禁裸调 `localStorage`、`AudioContext`、`navigator.vibrate` 或 `navigator.clipboard`**
   - 浏览器隐私模式、自动播放拦截与受限 WebView 禁用上述接口时，未包裹 `try / catch` 会直接引发整页白屏。
8. **严禁擅自删减已验收功能或把内容文案硬编码进逻辑引擎**
   - 朝代配色配置、9 档古建刻度、6 档匠作评级、16 字雅名库与 8 张图谱文案必须全部存放在 `[SECTION 3: GAME_DATA]`；后续迭代修小问题时严禁“改 A 丢 B”。

---

## 3. 强制工程标准（MUST DO）

### 3.1 单文件五段式物理锚点结构
`index.html` 必须严格按照下方 5 个固定注释锚点组织，总行数控制在 **750 ~ 980 行** 精炼区间内：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>榫卯登天 · 一榫一卯叠出千年</title>
  <!-- === [SECTION 1: CSS DESIGN TOKENS & STYLES] === -->
  <style>...</style>
</head>
<body>
  <!-- === [SECTION 2: HTML DOM SHELL] === -->
  <div id="app">...</div>

  <script>
    // === [SECTION 3: GAME_DATA] ===
    const GAME_DATA = { ... };

    // === [SECTION 4: SAFE STORAGE, UTILS & SOUND FX] ===
    const SafeStorage = { ... };
    function toCnNum(n) { ... }
    const SoundFX = { ... };

    // === [SECTION 5: CORE GAME ENGINE] ===
    const GameEngine = { ... };
  </script>
</body>
</html>
```

### 3.2 数学与交互核心不变量（严禁篡改）
1. **逻辑等比坐标系**：舞台内部 `.world-scaler` 固定逻辑宽 `360px`，由 JS 按 `scale = stageWidth / 360` 等比缩放并在 `resize` 时更新，保证手机与电脑端所有几何判定完全一致。
2. **帧率无关滑动**：`requestAnimationFrame` 主循环必须做 `dt = Math.min(0.05, (ts - lastFrameTs) / 1000)` 截断；监听 `visibilitychange` 切后台自动暂停，切回不瞬移、不直接失手。
3. **区间交集判定与最小承重宽**：
   - 台基宽 `220`、初件宽 `200`、宽上限 `200`、最小承重宽 `MIN_W = 18`、完美容差 `PERFECT_TOL = 6`。
   - 严丝合缝（`|dx| <= 6`）：吸附到 `prev.cx`，`combo + 1`，斗拱完美 `+12`、连击 `>=3` 加 `+6`（总宽封顶 `200`）。
   - 非完美一律使用区间交集 `ovW = min(currR, prevR) - max(currL, prevL)`：`ovW < 18` 必倒塌；第 1 件宽 `200` 落在 `220` 台基上未悬空（`ovW >= curr.w`）时不误切碎片；其余情况保留重叠段并将单侧悬出段生成 `.debris` 碎片下坠 `800ms` 后移除。
4. **DOM 保留与全景缩放兼顾**：
   - 1 ~ 15 层（`placedCount <= 45`）必须完整保留所有构件 DOM，确保第 9 层落成时 `.camera-rig` 全景拉远能展示从台基到塔刹的完整九层木塔（`transform-origin: 180px 100%`）。
   - 深层无尽（`placedCount > 45`）自动清理屏幕下方 `12` 层以外的历史构件 DOM，保留逻辑数据用于生成营造帖塔影。
5. **三通道零延迟防误触输入**：
   - 舞台使用 `pointerdown` 响应落料（`150ms` 输入冷却锁），设置 `touch-action: manipulation`；HUD 按钮严格阻止事件冒泡，点静音/暂停绝不误落构件。
   - 电脑端同步支持 `Space` / `Enter`（落料或重开）与 `Escape`（暂停/关闭弹窗）。
6. **双端响应式底线**：
   - 电脑端（`> 520px`）居中呈现带上下深檀木卷轴杆的 9:16 立轴画框（`width: 92vw; max-width: 410px; height: 92vh; max-height: 760px`）。
   - 手机端（`<= 520px`，重点覆盖 `375×667` 小屏）全屏无滚动条，`100vh` 兜底 `100dvh`，安全区采用 `var(--safe-area-inset-top, env(safe-area-inset-top, 0px))`。
7. **存储键名与安全容错**：
   - 持久化统一使用 `sunmao_save_v1` 键名，经 `SafeStorage`（`try / catch` + 内存降级）读写。
   - 音效统一经 `SoundFX`（`try / catch` 包裹，总音量 `<= 0.28`，首次交互初始化 `AudioContext`）发声。

---

## 4. 千问对话工作流与输出自检协议

1. **先汇报再出码**：每轮输出代码前，仅用 **不超过 3 行列表** 说明本轮新增或修改了哪些 `[SECTION]`，禁止冗余寒暄。
2. **三步推进不跳步**：
   - **Step 1**：搭建五段式骨架、立轴首页、逻辑 360 缩放、白描→彩画构件、区间交集削边/出挑/飞檐、倒塌演出与基础营造帖。
   - **Step 2**：注入五朝代色板与换代提示、四层平滑天色、9 档古建高度刻度、九层落成塔刹点灯全景演出与无尽衔接、8 张大木作图谱抽屉。
   - **Step 3**：注入 6 类 Web Audio 国风合成音效、暂停与切后台保护、营造帖本局塔影与可选中战绩文本、首页连点标题 5 次评委速览彩蛋。
3. **每次输出代码前必须在内部逐项打勾**：
   - [ ] 是否 0 省略号、HTML/CSS/JS 标签与括号 100% 闭合？
   - [ ] `<head>` 与全文是否 0 外部 CDN、0 外链图片/字体/音频？
   - [ ] 是否 0 `inset:`、0 Flex `gap:`、0 `?.`、0 `??`？
   - [ ] HUD 按钮点击是否已隔离冒泡，不会误触发构件落料？
   - [ ] `localStorage`、`AudioContext`、`navigator.vibrate` 是否全部包在 `try / catch` 内？
   - [ ] 第 1 ~ 9 层是否完整保留 DOM，且第 9 层落成高度恰好 `67.8 米`（超越应县木塔 `67.31 米`）？
