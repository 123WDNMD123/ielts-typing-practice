# 项目交接档案 · 雅思打字练习

> 只写**不可从代码中恢复**的信息：决策理由、否决原因、隐性红线、用户偏好。
> 生成于 2026-11-29（v2.4 上线后）。总长 ≤2000 字。

---

## 0. TL;DR

- **是什么**：雅思打字练习 Web 应用，生产 http://47.120.61.237:8000/（阿里云 ECS，无 HTTPS）
- **当前**：**v2.5 已上线**（动效打磨＋缺陷修复，不新增功能）。无在途任务。A1/A2/A3 已完成（见变更记录）
- **第一件事**：等用户定 v2.6 方向（第 6/7 节）；**不要自行挑方向开工**
- **绝不能碰**：生产 `data.db`；真实用户数据（`records` 3 / `favorites` 3 / `prefs` 23）；性能红线（第 4 节）
- **验证**：v2.5 起以 `gates`（18 项无头门禁）为准：`build-release.py` → 独立 QA 实例跑四组 gate 全 PASS；README 门禁 9/9
- **技术栈**：Python 3.11 标准库 + 原生 JS，**后端零第三方依赖、前端零构建**

---

## 1. 项目身份

| 项 | 内容 |
|---|---|
| 用途 | 雅思考生练打字 + 生词本 SM-2 复习；教师端看全班成绩 |
| 仓库 | `C:/Users/64146/WorkBuddy/打字练习` → `github.com/123WDNMD123/ielts-typing-practice` |
| 构建 | `python3 server-source/v2/build-release.py` → `server-source/v2/release/` 七文件 |
| 部署 | 见 README「部署」章节（链路长且有门禁，别凭记忆做） |

**环境怪癖**（每个都会浪费半小时）：

- **Playwright 不是标准安装**。真路径 `C:/Users/64146/.workbuddy-ai/binaries/node/versions/22.22.2-6/node_modules/@playwright/cli/node_modules/playwright-core`；浏览器 `C:/Users/64146/AppData/Local/ms-playwright/chromium-1248/chrome-win64/chrome.exe`。`verify-strip.js` 认 `PLAYWRIGHT_PATH`/`EDGE_PATH`，但 `verify/*.js` 大多**硬编码**（L12-13）。
- **验证服务必须用受管理的后台任务**。`(cmd &)` 随 shell 退出被杀 → curl refused。这是验证流程最常见的失败原因。
- **Workbench CLI** 在 `/c/Users/64146/AppData/Local/Programs/workbench/workbench.exe`，调用前必须 `export MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'`。
- 远端跑 Python **别内联** `python -c`（引号被 shell 吃）→ 写 `.py` → base64 落盘执行。2KB 内用 `echo <b64>|base64 -d>f` 比 `upload` 可靠（`exec`/`upload` 是**两个独立会话池**）。
- **别用空探针循环等 workbench 配额**——探测本身占会话。让重试循环直接执行实际任务。

---

## 2. 当前状态

### 2.1 已完成且验证可用（2026-11-29 实跑）

| 功能 | 判据 |
|---|---|
| v2.4 几何转场 | `diag-pagemorph.js` 6/6；`diag-chain.js` 9/9（336 帧、`maxFlies=2`、零残留） |
| v2.4 专注两档 | `diag-focus2.js` 17/17 |
| 主功能全量 | `accept.js` 38/38 |
| 错词回流 / 生词本筛选 / 三档面板 | 18/18 · 11/11 · 7/7 |
| 剥离安全 / README | `verify-strip.js` 6/6（303 函数全等）· `check-readme.py` 8/8 |
| 线上哈希 / 探针清理 | 三文件逐字节一致；id 43/44/45 已删且 records/favorites/prefs 零变化 |
| v2.4.1 引擎清理 | `accept` 38/38 · `diag-focus2` 17/17（逐值等价）· `diag-chain` 9/9 · `diag-pagemorph` 6/6 · `verify-strip` 6/6 · 线上 `live.js` 33/33 |
| v2.5 动效打磨 | 2026-12-05 发布：deploy 9 项健康检查全过、DB 7 表/4 条不变、公网六文件哈希一致（`999aa994`/`88206624`/`2a978c24`/`5ce87981`/`24700ee1`/`a6f3279c`）、server.py `d5a72d3e`、备份 `typing-v2-20261205_223558`；Release 资产 sha256 `9f22b59b…`。无头 Chromium 四组门禁 **18/18**：转场 8（桌面 morph / 快速 A→B→A / 移动端交叉 / 焦点右缘 0px 底缘 0.02px / 胶囊 / 重开 / 同 Tab / 减弱动效）· 浮层与数据 4 · 计时与离场 2 · 压测与档位 4；全程零 pageerror / console error；服务端单测 CSV/限流/keep-alive 通过；`check-readme --tag v2.5 --strict` 9/9 |

**线上哈希基线**（2026-11-29 17:34 实测，sha256 前 16 位，`curl --compressed` 解码后比对）：
index `0401678c` / tokens `c5290f99` / app.css `ccb9b5df` / data `5ce87981` / motion `2f6617a1` / app `dee9efec`（v2.4.1 起；v2.4 时是 tokens `eadfc640` / motion `8a4b9cad` / app `4146d632`）。
本地 `release/` 重构建后应与此六值全等，不等说明源码已改但未发布。

### 2.2 进行中

无。v2.4.1 已发布（§D-008 的重构按补丁版上线）。

### 2.3 已知损坏 / 未验证

| 问题 | 原因 | 是否阻塞 |
|---|---|---|
| `diag-focus2.js` 等硬编码 `teacher01` | 假定该教师已存在，全新库没有 | 否。先 `create_teacher('teacher01','ChangeMe-2026!')` |
| `verify-strip.js` 需两个 HTTP 服务 | 对比源码版(:8802) vs 剥离版(:8803) | 否。先起两个 `http.server` |
| `flow.js`/`diag.js`/`gates.js` 无断言 | 是诊断脚本不是门禁 | 否。断言在 `accept.js` |
| 无 HTTPS | 云安全组未放行 80/443，既有状态 | 否，属已知设计 |

---

## 3. 决策日志 ⭐

### D-001 · 页面转场用「独立飞行壳」而非本体变形
- **决定**：几何全交给挂 `body` 的纯壳（非等比插值），真页面只做 `opacity`。
- **理由**：壳里只有标题区克隆（静态文本），非等比看不出来；真页面有活列表，变形会毁字。
- **否决**：
  - 本体做「等面积等比缩放」→ **几何死结**。26.6 倍面积比得 `s≈0.194`，入口 `193×59` 横条等比后成 `85×133` 竖条，中心对上轮廓对不上。v2.3.1 已证伪，**别重试**。
  - 整页壳 → 会把正文全遮住一瞬，「黑屏闪一下」。
- **推翻条件**：页面标题区结构大改，`pageHero()` 探测失效。

### D-002 · 专注模式删掉「全屏」第三档
- **决定**：三档 → 两档，进入时机从「选定素材即沉浸」改「**首键进入**」。
- **理由**：全屏档**独占收益只有两条**——「打字卡铺满视口」和「曲线 64→56px」，前者过分打扰，后者仅 8px。
- **否决**：
  - 保留三档只改文案 → 独占收益太薄，多一套 CSS 状态要维护。
  - 把 `focus-full` 规则**改绑** `focus-half` → **实测移动端巨卡**（`cardH 4170px`、`bottomGap −3392px`）。必须**整段删除**。踩过一次，别再犯。
- **曾误判的坑**：`#liveCurveWrap` 默认 64px **一直可见**，`focus-full` 只压到 56px；`liveCurveStart` 的 `full` 指**动效档位**不是专注档。别被变量名骗。
- **推翻条件**：用户要求「无干扰写作模式」——那时应做独立视图而非 CSS 类叠加。

### D-003 · 两档上限写进代码钳制
- **决定**：`focusSet` 与 `focusDolly` 入口各钳一次 `FOCUS_LEVEL_MAX=1`。
- **理由**：原先只靠约定。实测 `focusSet(2)` 真会顶到 2——`focus-half` 被摘、景深 0.55→0、曲线 56→64，等于悄悄退回「无样式全屏档」。
- **否决**：只在 `focusSet` 钳 → `focusDolly` 是独立逐帧入口，绕过它也能设档。

### D-004 · `level < 2` 改无条件执行（不是 `level < 1`）
- **决定**：流内终点判据无条件执行。
- **否决**：`level < 1` → 语义错。0/1 都该走流内，只有已删的 2 档才走「铺满视口」。改成 `<1` 会让半专注时打字卡不填满空间。

### D-005 · 移动端不做几何转场
- **决定**：`pageMorph` 在 ≤930px 返回 `false`，回退 `pageCross`。
- **理由**：窄屏侧栏是**覆盖式抽屉**，按钮与页面不同层，从抽屉飞卡片观感错。
- **否决**：从汉堡按钮起飞 → 轨迹横穿内容区，且抽屉开合已有动画，两层叠一起乱。
- **推翻条件**：移动端改成常驻底部 Tab 栏（同层）则成立。

### D-006 · 清理脚本的安全闸门写进代码
- **决定**：先断言探针账号 `records=0` 且 `favorites=0`，任一非零**整体中止**；默认 dry-run。
- **理由**：一次性脚本靠人记住不可靠，闸门写进代码后即使直接 `--apply` 也删不到真实数据。
- **否决**：直接 `DELETE WHERE id IN (43,44,45)` → id 自增，生产库若有变动会删错人。

### D-007 · 探针路径改为目录扫描而非固化版本号（2026-11-29 整理）
- **决定**：新建 `.workbuddy-ai/verify/probe-env.js`，扫 `binaries/node/versions/*` 与 `ms-playwright/chromium-*` 取最新版本；46 个脚本的 `require('C:/…playwright-core')` 全换成 `require('./probe-env')`。截图输出路径改用 `ROOT = resolve(__dirname,'../..')`。同目录新增 `INDEX.md` 分三档：门禁 9 个 / 诊断 15 个 / 取证 20 个。
- **理由**：两条路径都带版本号（`22.22.2-6`、`chromium-1248`），升级后所有脚本一起失效；46 处重复硬编码等于 46 处待修。
- **否决**：
  - 只把路径抽成常量文件（仍硬编码版本号）→ 升级照样全断，只是从 46 处变 1 处，没解决根因。
  - 把一次性脚本移到 `archive/` 子目录 → 相对 `require('./probe-env')` 会断，且这些脚本的价值就是「原样可跑」，移动只得到整齐。
  - 合并 `flip/flip2`、`tokens/tokens2`、`trace/trace2/trace3` → 各自注释的观察目标不同，合并等于丢实验记录。
- **验证**：改造后 `node --check` 47/47；`accept.js` 38/38、`diag-pagemorph` 6/6、`diag-focus2` 17/17、`diag-chain` 9/9。
- **推翻条件**：Playwright 换成项目内 `devDependencies` 后，`probe-env.js` 可直接改回 `require('playwright-core')`。

### D-009 · v2.5 只打磨动效与修缺陷，不加功能（2026-12-05）
- **决定**：按用户指令「下一版打磨动效（精细地 彻底地）并且查找 bug」执行；不新增功能；**不做 HTTPS**（用户原话「不再提HTTPS，不弄它」）。
- **范围**：页面转场（移动端退场 / 连切 / 离场页取错）、专注（胶囊二次淡入 / 浮层暂停计时 / resize 收束）、列表与克隆层（观察器泄漏 / 去 id / inert）、档位（lite 错峰 / 减弱动效实时化 / will-change 收口 / 常驻流光合成化）、服务端（安全头 / 限流 IP / CSV 注入）。
- **否决**（留给 v2.6，不在本版扩大改动面）：统一 401 登录跳转与成绩暂存、全站 fetch 超时、跨账号偏好清理、键盘 spacer 缩放。它们跨全站或涉及账号语义，塞进动效版无法用同一套回归证明。
- **验证**：独立 QA 实例 18/18 门禁（四组 gate）+ 服务端单测；README 门禁 9/9。
- **推翻条件**：v2.6 的功能方向若要求动效接口变更，以新决策覆盖本条。

### D-008 · 专注镜头改用引擎 dolly，删掉四个零调用接口（2026-11-29，已发布）
- **决定**：`focusDolly` 不再自建 rAF 循环，改 `E.dolly({duration, ease, onStart, onFrame, onSettle})`；引擎的 `dolly()` 变成唯一时钟。删除 `leave` / `staggerEnter` / `setBackdropBlur` / `ensureBlurLayer` 及 `tokens.css` 的 `.motion-blur-layer`（全站零调用）。`enter()` 的 `fill` 由 `'both'+cancel()` 改 `'backwards'`。`focusDollyRaf` / `focusDollyGen` / `focusDollyDefer` 三个计数器一并移除。
- **理由**：首帧锚定、末帧 `performance.now()` 复核这两条保护原先各存一份，改一处漏一处就是「末帧跳变」复发；两套 gen 并存时，`cancelDolly()` 永远没人调。
- **否决**：
  - 把几何也搬进引擎 → 几何强依赖 app 的 `focusSnapshot/focusDollyApply/liveCurveDraw`，搬进去等于让引擎反向依赖业务，比重复更糟。
  - 保留 `staggerEnter` 让 `playIn` 改调它 → `playIn` 是**逐项** IntersectionObserver 调度（滚入才播、保留各自 index 延迟），批量 API 用不上；现在只剩一份错峰数学，注释写明分工。
  - 抽 `AnimSlot` 统一五套状态机（page/sheet/modal/flies/dolly）→ 差异在「钉终值字段清单」本身（pageKill 清 9 个、modalKill 清 2 个），抽象必须声明式列字段，反而把差异藏起来；残影缺陷的成因是漏清字段，不是缺抽象。**别在没有具体残影 bug 时做这个重构。**
  - JS 改读 `--dur-*`（CSS 已减半）消除第二份减半逻辑 → `dur()` 会变成依赖计算样式且在档位切换时需重读；现设计读 `--motion-base-*` 原值 + 自带换算，更少失效点，且门禁 A 已钉住两侧数值相等。
- **误读纠正**：`.word-card{animation:appear}` 与 JS `enter/flip` 不是「双轨浪费」。CSS `appear` 是**降级路径**（`showWordCard` 里 FLIP 量不到矩形时走 `replayCssAnimation`），`card.style.animation='none'` 是两条路径的切换开关，失败分支会 `animation=''` 恢复。两套参数已对齐（base + 8px）。
- **验证**：`accept` 38/38、`diag-focus2` 17/17（**输出逐值等价，容差 0.5px 内零差异**）、`diag-chain` 9/9、`diag-pagemorph` 6/6、`verify-strip` 6/6（303 函数全等）、`node --check` 通过。
- **代价**：`app.js` 净减 ~1KB（4282→3248 字符的镜头段），`motion.js` 减 4 个导出；动画代号计数器从 7 个减到 5 个。
- **推翻条件**：若要做「无干扰写作模式」独立视图，`dolly()` 的 onFrame 契约需要扩展（当前只给 `t` 与 `now`）。

---

## 4. 约束与约定（硬性）

**风格**：前端六文件**不打 bundle、不用构建工具**。注释写「为什么」不写「做什么」。版本号 `vX.0` 架构 / `vX.Y` 功能 / `vX.Y.Z` 纯补丁——**当前 v2.5，下一个新功能是 v2.6**。

**目录**：`server-source/v2/` 是权威源码，`release/` 是产物**别手改**。`index.server.html` 是 v1.8 回滚基线**别动**。

**依赖**：后端**禁第三方库**（ECS 只有标准库，装了就得维护 venv）；前端**禁 npm**（音标字体内嵌 base64 woff2，因目标机可能缺 IPA 字形）。

**用户偏好**：
- 要「设置页面那样的过渡」= **几何变形**，不是淡入淡出。
- 说过「**双壳同屏三层会掉帧的话 不用管**」= 观感优先于帧率。
- 回复要给**判据数字**（"17/17"）而非"应该没问题"。
- 会质疑过度设计。删功能必须**给判据**（"独占收益只有 8px"），不能只说"简化了"。

**红线**：生产 `data.db` 永不覆盖（发布只换 `public/`）。大尺寸常驻动画禁 `blur`（用径向渐变）、动画只 `translate` 不 `scale`、`backdrop-filter` 不与常驻动画同屏。任何清理脚本必须内置断言。

---

## 5. 地雷区 ⚠️

| 地雷 | 为什么危险 | 正确做法 |
|---|---|---|
| 把 `focus-full` 规则改绑 `focus-half` | 移动端 `cardH 4170px`、`bottomGap −3392px` | **整段删除**。半专注规则必须与 v2.3.1 **逐条 1:1 相同（10 条）** |
| WAAPI 多帧 keyframes 不写 `offset` | 三帧平均分布到 33%/66%，壳提前变透明→与真页错开成**空档** | 每帧显式 `offset`。另：`easing` 作用于**整条时间轴**，分拍要用 `delay+duration` 拆两条动画 |
| 用 `(cmd &)` 起验证服务 | 随 shell 退出被杀 | 受管理的后台任务 |
| `pageCross` 改回 `!hidden` 判旧页在场 | `switchTab` 已先隐藏旧页 → 移动端旧页瞬没，交叉转场只剩新页 | 调用方给了 out 就先摘 hidden，退场结束再补 |
| 给 `#focusCapsule` 加回 CSS 入场动画 | 落定摘 `focus-dolly` 时 animation 从 none 变回 keyframes，从 0 重播（实测掉到 0） | 显影只走 focusDolly 的逐帧 opacity |
| 在 `switchTab` 里先 `resetSession` 再取旧页 | 打字区已隐藏，离场页回落到被放出来的设置页 | 旧元素在 reset 之前捕获并传 `animatePage(t, outEl)` |
| 拿 `.workbuddy-ai/strip-dist/` 核线上哈希 | 那是 **11-27 旧产物**，会误判「线上不是最新」 | 用 `.workbuddy-ai/tmp/dist/` |
| 直接 `git push` 遇 502 | 代理不稳 | 先 `git -c http.sslBackend=openssl -c http.version=HTTP/1.1 push`；仍失败才走 Contents API |
| 发布忘跑 README 门禁 | 会拦下「进位说明写旧版本」这类滞后 | 发布前 `check-readme.py` 要 8/8 |
| 在生产库塞测试数据 | 真实统计失真 | 浏览器判据用临时账号跑完即清；本地用隔离沙箱 |

---

## 6. 下一步行动

- [x] **A1/A2/A3 · v2.5 动效打磨与缺陷修复**（2026-12-05 完成，见 §2.1 与 §9）
- [ ] **A4 · 问用户 v2.6 方向**：候选见 §7；**不要自行开工**。

### 历史任务（v2.5 之前）

- [ ] **A1 · 确认基线未漂**
  - 完成标准：`build-release.py` 无报错；隔离后端下 `accept.js` 输出 **38 PASS / 0 FAIL**
  - 步骤（顺序不能反）：① 建 `<sandbox>/public/`，`server.py` 放 `<sandbox>/`、六文件放 `public/`；② **先启服务**（表在启动时建）；③ 再 `create_teacher('teacher01','ChangeMe-2026!')`——先建报 `no such table: users`；④ `BASE=... node accept.js`
  - 注意：不建教师账号则 B 组起全 FAIL，**会被误判成回归**
- [ ] **A2 · 问用户下一个需求**
  - 完成标准：用户明确说出方向；涉及第 7 节任一问题则按选择记录决策
  - 注意：**不要自行挑方向开工**，本项目每版改动面都不小
- [ ] **A3 · 实现 + 验证 + 上线**
  - 完成标准：对应判据全过 + `verify-strip.js` 6/6 + `check-readme.py` 8/8 + 线上三文件哈希一致
  - 注意：版本进位、README 同步、Release tag、清理探针账号，**四件套缺一不可**

---

## 7. 待用户决策

1. ~~要不要补 HTTPS？~~ **2026-12-05 用户明确「不再提 HTTPS，不弄它」，关闭该项。**
2. **v2.6 做什么方向？** v2.5 已上线。候选：移动端深耕 / 更多题型 / 数据可视化 / 纯动效打磨；工程债候选：统一 401 登录跳转与成绩暂存、全站 fetch 超时、跨账号偏好清理、键盘 spacer 缩放。**等用户选，别自行开工。**
3. ~~46 个探针脚本要不要整理？~~ **已整理（D-007）**：路径配置化 + `INDEX.md` 三档索引，46 个脚本全部保留可跑。

---

## 8. 关键文件指针

| 路径 | 职责 |
|---|---|
| `server-source/server.py` | 后端全部：路由、SQLite 建表迁移、鉴权、静态服务（1234 行） |
| `server-source/v2/app.js` | 业务：练习流程、专注镜头、页面切换调度（`switchTab` L26、`animatePage` L77） |
| `server-source/v2/motion.js` | 动效引擎（`pageMorph` L590、`pageKill` L478） |
| `server-source/v2/app.css` | 样式；半专注 10 条规则是契约 |
| `build-release.py` / `verify-strip.js` / `check-readme.py` | 构建 / 剥离门禁 / README 门禁 |
| `.workbuddy-ai/verify/` | **47 个 js 探针**（不在项目根，别去 `verify/` 找）。先读同目录 `INDEX.md`：分门禁/诊断/取证三档。`probe-env.js` 统一解析浏览器路径 |
| `README.md` | 面向人的完整文档（版本历史、部署、判据），改动须过门禁 |
| `.workbuddy-ai/memory/MEMORY.md` | **长期记忆，密度比本档案高——先读它** |

---

## 9. 变更记录

| 日期 | 模型 | 变更摘要 |
|---|---|---|
| 2026-11-29 | deepseek-v4.1-flash-1017 | 初始交接档案。v2.4 已上线（112 项判据），探针已清，无在途任务 |
| 2026-11-29 | DeepSeek-V4.1-Flash（接手） | 冷启动核查通过：`build-release.py` 无报错、`accept.js` 38/38、`check-readme.py` 8/8、线上六文件逐字节一致；补线上哈希基线、探针目录行；修正 `server.py` 行数 1240→1234；`verify-strip.js` 未复验 |
| 2026-11-29 | DeepSeek-V4.1-Flash（接手） | 探针整理（D-007）：46 个脚本路径配置化 + `INDEX.md`；改造后四道判据复跑 38/38、6/6、17/17、9/9。用户答「v2.5 先不做」「HTTPS 暂不做」 |
| 2026-11-29 | DeepSeek-V4.1-Flash（接手） | 动效引擎重构（D-008）：专注镜头接引擎 `dolly`、删 4 个零调用接口、`enter` 改 `fill:backwards`；五道门禁全过且几何逐值等价 |
| 2026-11-29 | DeepSeek-V4.1-Flash（接手） | **v2.4.1 发布**：README 进位 + `check-readme --tag v2.4.1 --strict` 9/9 → deploy 9 项健康检查全过、DB 7 表/3 条不变、公网六文件逐字节一致 → 线上 `live.js` 33/33 → tag/Release 已建（含归档资产）。`live.js` 的「37 个 API」断言在 v2.4 就已失效，已改为按名称校验 |
| 2026-12-05 | DeepSeek Harness（接管） | **v2.5 上线**：两次 deploy（首次修复 COOP 在 HTTP 下告警后重发），9 项健康检查全过、DB 7 表/4 条成绩不变、公网六文件逐字节一致、生产页零 pageerror；tag/Release v2.5 + 归档资产已建（sha256 `9f22b59b…`）。 |
| 2026-12-05 | DeepSeek Harness（接管） | **v2.5 开发完成**：动效/交互修复 18 项（移动端 pageCross 退场、pageKill keep、胶囊二次淡入、设置关闭重开、同 Tab 闪屏、浮层暂停计时、离场页取错、resize/切档收束、playIn 观察器泄漏、词卡定时器、SRS 清空与自评并发、深色默认色残留、克隆层 inert/去 id、dolly 异常复位、modalKill 无参、确认框取消后动作）；CSS 性能回线（流光改 transform、飞行期停循环、will-change/delay 收口、减弱动效实时化）；服务端安全头/CSP、限流 IP、CSV 注入。QA 门禁 18/18、服务端单测全过、README 9/9 |
| 2026-12-05 | DeepSeek Harness（接管） | 接管服务器与仓库。实例 `i-f8zifsmhy00kro1q0pvw` 自 11-29 18:45 停机、站点离线，12-05 20:16 开机后服务自动恢复（unit 为 enabled）；复验线上六文件与 v2.4.1 哈希基线逐字节一致、Release 资产 sha256 一致、`data.db` integrity ok（users 13 / records 3 / favorites 3 / prefs 23 未变）。新增每日 03:30 生产库在线快照（保留 14 天，`/root/typing-backup/db`）与 `typing-practice.log` 轮转；应用源码零改动 |