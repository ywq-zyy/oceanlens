# Issue #12 验收证据（WP26 · 首页逐行浮现动效、海洋轻音效与微交互）

- 证据时间：2026-12-19T20:19:05+08:00（Asia/Shanghai）
- 代码基线：`origin/beta @ 10d422d`
- 功能分支：`feat/mobile-ui-wp26`，提交：`fd2046a`（与 Issue #11 的 `feat/mobile-ui` 分支拆开，便于两个 PR 独立评审/合并）
- 根目录构建（本机原无 `pwsh`，使用 PowerShell 7.7.1 便携版）：
  - `npm run build:h5` → `EXIT=0`
  - `npm run build:app` → `EXIT=0`
- 静态资源红线：`apps/client/static/` = **2,052,996 B / 1.958 MiB**（< 2.0 MiB）
- H5 输出中无音频文件（0 个 `.wav`）；App-Plus 输出有 3 个音频文件：
  - `ripple.wav` 4,524 B；`drop.wav` 4,844 B；`sonar.wav` 5,164 B；合计 **14,532 B**（< 20 KB，单文件均 < 6 KB）
  - App-Plus 构建产物中实际生成：`assets/ripple.04fa3514.wav`、`assets/drop.def1b5bc.wav`、`assets/sonar.1f1fa0a4.wav`
- H5 23 页全站扫描（见 `audit/h5-23-pages-audit.json`）：23 个页面/路由全部 `pageErrors=0`、`consoleErrors=0`、`httpErrors=0`、`overflowX=false`、`brokenImg=0`

## 动效与反馈实现核对

### 1. 首页首屏 4 阶序贯入场

| 阶段 | 元素 | 延迟 |
| --- | --- | --- |
| 1 | 海况胶囊 `.geo-capsule` | 0ms |
| 2 | Hero 轮播 `.hero-banner` | 60ms |
| 3 | 附近推荐 `.geo-rec-card` / 五大群系 `.biome-entry` 横滑 | 120ms + 35ms/卡 |
| 4 | 今日海洋生灵 `.daily-card` | 180ms |

- 单卡入场 300ms，曲线 `cubic-bezier(0.22, 1, 0.36, 1)`，仅 `transform: translate3d(0, 24rpx, 0)` + `opacity`；`animation-fill-mode: backwards`，不动画 `height/margin/top`。
- 自动验证（`verify/issue12-home.json`）中，首屏元素的 `animationName=ocean-rise`、`animationDuration=0.3s`，延迟完整匹配上表。

### 2. 双列瀑布流逐行浮现

- `delay = Math.min(Math.floor(batchIdx / 2), 4) * 60 + (batchIdx % 2) * 32`（ms）。
- 初始批次（12 张）：`0,32,60,92,120,152,180,212,240,272,240,272`。
- 触底加载第 2 页后，新卡 `batchIdx` 从 `0` 重新计数，旧卡保持原批次；`feedGeneration` 在分页时保持不变，在换频道/换一批/下拉刷新时递增并重新入场。
- 自动验证（`verify/issue12-home.json`）：首屏 12 张 → loadMore 后 24 张；新批次 `batchIdx=0..11`；频道切换后新批次 `batchIdx=0..11`、`feedGeneration=2`；无横向溢出/页面错误。
- 骨架屏（`SkeletonList.vue`）：Shimmer 扫光 + 柔呼吸；`prefers-reduced-motion` 下关闭动画。自动验证中观测到 `background-image=linear-gradient(100deg, ...)`、`animationName=skeleton-shimmer-*`。

### 3. 微交互

- 卡片按压：首页卡片 `scale(0.975)`，`110ms cubic-bezier(0.22,1,0.36,1)`；`prefers-reduced-motion` 下关闭缩放。
- 频道切换下划线：由 JS 测量当前 chip 中心驱动 `transform`，`280ms cubic-bezier(0.34, 1.56, 0.64, 1)` 弹性滑动；自动验证中下划线与当前 chip 中心一致（如 169.42px = 169.42px），横向滚动仍可用（scrollWidth 521 / clientWidth 365，scrollLeft 156）。
- 主题切换：page 背景色、卡片表面/边框/文字/阴影统一 260ms ease；主题插画 260ms 淡入；在首页自动验证中 `feed-card` 的过渡时长为 `0.11s(transform), 0.26s(background-color/border-color/color/box-shadow)`。
- 收藏成功：`.fav-pop` 图标弹性动画；自动验证捕获 `.fav-pop` class 出现，并伴随水滴音 + 轻震。
- 表单错误：`AuthField` 与登录/注册协议错误 `.error-shake` 320ms / ±10rpx；自动验证 3 个错误元素均 `animationName=ocean-shake`。
- 打卡超半径：错误回执 `.receipt-box.is-error.error-shake`；自动验证 `animationName=ocean-shake`。
- AI 工具卡片：由全局 `App.vue` 规则 `.tools-card` 上浮渐入；自动验证 `animationstart` 事件 `animationName=ocean-rise`，`0.3s`、`cubic-bezier(0.22, 1, 0.36, 1)`、`backwards`（`#11` 分支只改聊天样式，不重复添加）。

### 4. 海洋轻音效 + 触感

- 新增 `apps/client/utils/sound.js`：
  - H5：Web Audio API 实时合成，0 KB 新增静态资源；由自动验证确认点击切频道/换肤时创建 AudioContext 并调度振荡器；关闭 `soundEnabled` 后切换频道不再调度。
  - App-Plus：仅 3 个 WAV 文件；单实例池化 `uni.createInnerAudioContext()`；默认音量 26%–34%；发错误低音复用 `ripple.wav` 并以 0.62× 降速播放（控制在 3 个文件额度内）。
  - 轻震：App-Plus `uni.vibrateShort({ type: 'light' })`；H5 支持时使用 `navigator.vibrate(12)`。
  - 应用 `onHide` 时调用 `releaseFeedbackAudio()` 释放音频上下文/销毁音频池。
- 触发点：
  - 切频道/换肤 → `ripple`（轻水波）
  - 收藏/打卡成功 → `drop`（水滴上升）+ 轻震
  - 识图/AI 工具完成 → `sonar`（声纳回响）+ 轻震
  - 超半径/错误拦截（打卡、定位、识图、登录/注册校验、聊天错误）→ `error`（低音）+ 轻震
- 设置入口：我的 → 外观/排印设置 →「交互反馈」下新增「交互轻音效」「触感微震动」开关，默认开启，持久化到 `ui_settings_v1`。自动验证（`verify/issue12-settings.json`）确认关闭 → 重载后保持关闭 → 再恢复开启，且两个开关互不连带。

## 截图（稳态；动效时序见上方表格）

- `screenshots/home-top-caustics-vs-abyss.png`：首页首屏，深海流光 vs 静谧深渊
- `screenshots/home-feed-caustics-vs-abyss.png`：双列瀑布流（综合推荐），深海流光 vs 静谧深渊
- `screenshots/settings-feedback-caustics-vs-abyss.png`：外观/排印设置中的轻音效与触感开关，深海流光 vs 静谧深渊

截图环境：H5 手机视口 390×844、@2x、无头 Edge；截图取自动效完成后的稳态，不包含录屏。

## 原始验证文件

- `verify/issue12-home.json` — 首页批次/延迟、频道下划线、主题切换、音效开关、减弱动效、骨架屏 Shimmer
- `verify/issue12-settings.json` — 两个开关默认值、互不连带、持久化与重载
- `verify/issue12-interactions.json` — 登录表单错误、收藏 Pop、打卡成功/超半径错误、H5 音效与轻震计数
- `verify/issue12-chat-tools-animation.json` — AI 工具卡片入场动画
- `verify/issue12-channel-scroll.json` — 频道横滑仍可用
- `audit/h5-23-pages-audit.json` — 全站 23 页扫描

> 说明：`issue12-interactions.json` 中的 1 条 400 控制台错误来自测试主动触发「超半径模拟打卡」，为服务端预期校验失败，不是页面运行时异常。

## 未验证项（诚实记录）

- 当前自动化环境没有已连接的 Android 真机，也没有可确认的 DCloud 云打包登录态；因此 **App-Plus 上 3 个 WAV 的实际播放、音量质感与 `uni.vibrateShort` 真机轻震尚未验收**。H5 端的 Web Audio、触控开关、页面动效与构建产物资产已通过自动验证，App-Plus 构建已通过且音频资产已实际打包进产物路径。
- 如需按 Issue #12 验收顺序，建议在与 Issue #11 相同的 Android 真机上一起补测：切频道/换肤音效、收藏成功音效、打卡成功/超半径音效与轻震，以及首页首屏/瀑布流观感。
