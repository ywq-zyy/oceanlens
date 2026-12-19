# Issue #12 验收证据（WP26 · 首页逐行浮现动效、海洋轻音效与微交互）

- 证据时间：2026-12-20T01:01+08:00（Asia/Shanghai）
- 对应 PR：[milechazi/oceanlens#20](https://github.com/milechazi/oceanlens/pull/20)
- 代码基线：`origin/beta @ 10d422d`
- 功能分支：`feat/mobile-ui-wp26`
  - 初版：`fd2046a`（首次提 PR 的提交）
  - 评审修复：`e6d2948`（音效/触感异常隔离）→ `d857fee`（等首屏头部布局稳定后再观察瀑布流进入视口）
- 根目录构建（本机原无 `pwsh`，使用 PowerShell 7.7.1 便携版）：
  - `npm run build:h5` → `EXIT=0`
  - `npm run build:app` → `EXIT=0`（在 `d857fee` 上重新构建）
- 静态资源红线：`apps/client/static/` = **2,052,996 B / 1.958 MiB**（< 2.0 MiB）
- H5 输出中无音频文件（0 个 `.wav`）；App-Plus 输出有 3 个音频文件：
  - `ripple.wav` 4,524 B；`drop.wav` 4,844 B；`sonar.wav` 5,164 B；合计 **14,532 B**（< 20 KB，单文件均 < 6 KB）
  - App-Plus 构建产物中实际生成：`assets/ripple.04fa3514.wav`、`assets/drop.def1b5bc.wav`、`assets/sonar.1f1fa0a4.wav`
- **H5 入口巡检**（见 `audit/h5-23-pages-audit.json`）：覆盖 23 个路由入口；其中 `edit` 与 `security` 实际落到登录页，因此写作「23 个入口巡检」，不按 23 个独立业务页口径统计。全部入口 `pageErrors=0`、`consoleErrors=0`、`httpErrors=0`、`overflowX=false`、`brokenImg=0`。

## 动效与反馈实现核对

### 1. 首页首屏 4 阶序贯入场（启动延迟与完整结束分开标注）

| 阶段 | 元素 | 启动延迟 | 完整结束（启动延迟 + 300ms） |
| --- | --- | --- | --- |
| 1 | 海况胶囊 `.geo-capsule` | 0ms | 300ms |
| 2 | Hero 轮播 `.hero-banner` | 60ms | 360ms |
| 3 | 附近推荐 `.geo-rec-card` / 五大群系 `.biome-entry` 横滑 | 120ms + 35ms/卡 | 420ms + 35ms/卡（群系第 5 卡 560ms） |
| 4 | 今日海洋生灵 `.daily-card` | 180ms | 480ms |

- 单卡入场 **300ms**，曲线 `cubic-bezier(0.22, 1, 0.36, 1)`，仅 `transform: translate3d(0, 24rpx, 0)` + `opacity`；`animation-fill-mode: backwards`，不动画 `height/margin/top`。
- 四阶的**启动延迟**都在 400ms 内（最晚 180ms）；若按最后一帧完全结束计算，群系第 5 卡为 560ms、今日卡为 480ms。评审建议已采纳，PR 与截图脚注均按此双口径标注。
- 自动验证（`verify/issue12-home.json`）中，首屏元素的 `animationName=ocean-rise`、`animationDuration=0.3s`，启动延迟实测完整匹配上表。

### 2. 双列瀑布流逐行浮现 + 屏外不空转（评审非阻塞建议）

- `delay = Math.min(Math.floor(batchIdx / 2), 4) * 60 + (batchIdx % 2) * 32`（ms，**启动延迟**）。
- 初始批次（12 张）启动延迟：`0,32,60,92,120,152,180,212,240,272,240,272`；单卡 300ms，**完整结束最晚约 572ms**。
- 触底加载第 2 页后，新卡 `batchIdx` 从 `0` 重新计数，旧卡保持原批次；`feedGeneration` 在分页时保持不变，在换频道/换一批/下拉刷新时递增并重新入场。
- **视口放行**：默认首页停留在顶部时，首批瀑布流卡片的动画先暂停在首帧（`feed-pending` + 等待类），不提前空转；等首屏头部/附近推荐/群系布局稳定后，用 `uni.createIntersectionObserver` 观察 `.waterfall`，用户实际滑到瀑布流进入视口才移除等待类、开始逐行错峰入场。若极少数端不支持观察器，9s 兜底放行，不会长期隐藏内容。换频道/重试后若仍在等待，会重新绑定观察器。
- `verify/issue12-feed-reveal.json`（最终代码，390×844）实测：停留在顶部 1.2s 时 `feedRevealPending=true`、12 张卡均为 `feed-reveal-wait`、`animationPlayState=paused`、首卡 opacity=0、`bodyScrollTop=0`、`waterfallTop=1028`；用真实滚动把 `.waterfall` 移入视口后 **52ms** 放行（`pending=false`、等待类 0、`animationPlayState=running`、`bodyScrollTop=1341`）；再等 900ms 首卡 opacity=1；无页面/控制台错误。连续 3 次复跑一致（释放耗时 44–65ms）。
- 骨架屏（`SkeletonList.vue`）：Shimmer 扫光 + 柔呼吸；`prefers-reduced-motion` 下关闭动画。自动验证中观测到 `background-image=linear-gradient(100deg, ...)`、`animationName=skeleton-shimmer-*`。

### 3. 微交互

- 卡片按压：首页卡片 `scale(0.975)`，`110ms cubic-bezier(0.22,1,0.36,1)`；`prefers-reduced-motion` 下关闭缩放。
- 频道切换下划线：由 JS 测量当前 chip 中心驱动 `transform`，`280ms cubic-bezier(0.34, 1.56, 0.64, 1)` 弹性滑动；自动验证中下划线与当前 chip 中心一致（如 169.42px = 169.42px），横向滚动仍可用（scrollWidth 521 / clientWidth 365，scrollLeft 156）。
- 主题切换：page 背景色、卡片表面/边框/文字/阴影统一 260ms ease；主题插画 260ms 淡入；在首页自动验证中 `feed-card` 的过渡时长为 `0.11s(transform), 0.26s(background-color/border-color/color/box-shadow)`。
- 收藏成功：`.fav-pop` 图标弹性动画；自动验证捕获 `.fav-pop` class 出现，并伴随水滴音 + 轻震。
- 表单错误：`AuthField` 与登录/注册协议错误 `.error-shake` 320ms / ±10rpx；自动验证 3 个错误元素均 `animationName=ocean-shake`。
- 打卡超半径：错误回执 `.receipt-box.is-error.error-shake`；自动验证 `animationName=ocean-shake`。
- AI 工具卡片：由全局 `App.vue` 规则 `.tools-card` 上浮渐入；自动验证 `animationstart` 事件 `animationName=ocean-rise`，`0.3s`、`cubic-bezier(0.22, 1, 0.36, 1)`、`backwards`（`#11` 分支只改聊天样式，不重复添加）。

### 4. 海洋轻音效 + 触感（含评审阻塞项修复）

- 新增 `apps/client/utils/sound.js`：
  - H5：Web Audio API 实时合成，0 KB 新增静态资源；由自动验证确认点击切频道/换肤时创建 AudioContext 并调度振荡器；关闭 `soundEnabled` 后切换频道不再调度。
  - App-Plus：仅 3 个 WAV 文件；单实例池化 `uni.createInnerAudioContext()`；默认音量 26%–34%；错误低音复用 `ripple.wav` 并以 0.62× 降速播放（控制在 3 个文件额度内）。
  - 轻震：App-Plus `uni.vibrateShort({ type: 'light' })`；H5 支持时使用 `navigator.vibrate(12)`。
  - 应用 `onHide` 时调用 `releaseFeedbackAudio()` 释放音频上下文/销毁音频池。
- **评审修复（CHANGES_REQUESTED → 已修正）**：
  - `playFeedback()` 内对声音和触感做**独立**安全边界：声音块和触感块各自 `try/catch`，任何声音异常都不外溢，也不影响 `options.haptic` 的触感执行；触感只受 `hapticEnabled` 控制。
  - H5 `ensureH5AudioContext()` 对 `new AudioContext()`、`state` 读取、`resume()` 的同步异常兜底；`playH5Feedback()` 对 `createGain()`、`master.connect()` 及后续调度整体 `try/catch`，异常时静默降级并尝试断开 master。
  - `releaseFeedbackAudio()` 先清空上下文引用再 `close()`，同步 throw 与 `close()` 返回的 rejected Promise 都被处理（`.catch(() => {})`）；App-Plus 池的 `stop()`/`destroy()` 同样逐项隔离。
  - 由于 `playFeedback()` 不再抛错：频道切换可继续完成 `tab=key` 赋值，识图继续执行 `saveHistory`，打卡成功保持 `is-success` 回执。
- 触发点：
  - 切频道/换肤 → `ripple`（轻水波）
  - 收藏/打卡成功 → `drop`（水滴上升）+ 轻震
  - 识图/AI 工具完成 → `sonar`（声纳回响）+ 轻震
  - 超半径/错误拦截（打卡、定位、识图、登录/注册校验、聊天错误）→ `error`（低音）+ 轻震
- **音频初始化失败自动验证（`verify/issue12-feedback-isolation.json`）**：在 H5 页面注入「`AudioContext` 构造器同步抛错」的浏览器环境，结果：
  - 频道仍从 `🔥综合推荐` 切到 `🎬生态影像`（音频尝试 1 次，页面/控制台/HTTP 错误增量 0）；
  - 识图仍展示 `大弹涂鱼` 结果，识别历史 `recognize_history:u_seed_demo` 0→1 条、`errorMessage=''`，轻震 +1；
  - 模拟坐标打卡仍显示 `receipt-box is-success`，回执 `模拟坐标打卡校验通过`，轻震 +1，未进入失败分支；
  - 声音开/触感关（音频抛错）：音频仍尝试 1 次、震动 +0；声音关/触感开：音频尝试 0 次、震动 +1；两开关独立并于测试后恢复；整页 `pageErrors=0 / consoleErrors=0 / httpErrors=0`。
- **Node 隔离单测（`verify/issue12-sound-unit.json`）**：构造器抛错、`createGain` 抛错、`master.connect` 抛错、`resume()` rejected Promise、`close()` rejected Promise 与 `close()` 同步抛错全部不外溢；`unhandledRejections=[]`；触感在声音失败时仍执行；开关独立结果同浏览器验证。
- 设置入口：我的 → 外观/排印设置 →「交互反馈」下新增「交互轻音效」「触感微震动」开关，默认开启，持久化到 `ui_settings_v1`。自动验证（`verify/issue12-settings.json`）确认关闭 → 重载后保持关闭 → 再恢复开启，且两个开关互不连带。

## 截图（2026-12-20 按最终代码重拍，稳态）

- `screenshots/home-top-caustics-vs-abyss.png`：首页首屏，深海流光 vs 静谧深渊
- `screenshots/home-feed-caustics-vs-abyss.png`：双列瀑布流（滚动到视口、动画完成后），深海流光 vs 静谧深渊
- `screenshots/settings-feedback-caustics-vs-abyss.png`：外观/排印设置中的轻音效与触感开关，深海流光 vs 静谧深渊

截图环境：H5 手机视口 390×844、@2x、无头 Edge；截图均为动效完成后的稳态。脚注已按评审口径区分启动延迟和完整结束时间。

## 原始验证文件

- `verify/issue12-home.json` — 首页批次/延迟、频道下划线、主题切换、音效开关、减弱动效、骨架屏 Shimmer
- `verify/issue12-feed-reveal.json` — 首批瀑布流在顶部保持暂停、滚入视口后释放、动画完成后 opacity
- `verify/issue12-feedback-isolation.json` — AudioContext 构造抛错时频道切换、识图历史、打卡成功、触感独立开关的浏览器验证
- `verify/issue12-sound-unit.json` — `sound.js` H5 隔离单测（构造/增益/连接/resume/close 拒绝、无未处理拒绝）
- `verify/issue12-settings.json` — 两个开关默认值、互不连带、持久化与重载
- `verify/issue12-interactions.json` — 正常路径：登录表单错误、收藏 Pop、打卡成功/超半径错误、H5 音效与轻震计数
- `verify/issue12-chat-tools-animation.json` — AI 工具卡片入场动画
- `verify/issue12-channel-scroll.json` — 频道横滑仍可用
- `verify/issue12-build-assets-check.json` — 最终提交的 H5/App-Plus 音频资产与静态资源检查
- `audit/h5-23-pages-audit.json` — 23 个 H5 入口巡检（`edit`/`security` 落登录页）

> 说明：正常路径 `issue12-interactions.json` 中的 1 条 400 控制台错误来自测试主动触发「超半径模拟打卡」，为服务端预期校验失败，不是页面运行时异常；隔离测试文件为 0 条控制台错误。

## 未验证项（诚实记录）

- 当前自动化环境没有已连接的 Android 真机，也没有可确认的 DCloud 云打包登录态；因此 **App-Plus 上 3 个 WAV 的实际播放、音量质感与 `uni.vibrateShort` 真机轻震尚未验收**。H5 端的 Web Audio、触感开关、页面动效、异常隔离与构建产物资产已通过自动验证；App-Plus 构建已通过且音频资产已实际打包进产物路径。
- 如需按 Issue #12 验收顺序，建议在与 Issue #11 相同的 Android 真机上一起补测：切频道/换肤音效、收藏成功音效、打卡成功/超半径音效与轻震，以及首页首屏/瀑布流观感。
