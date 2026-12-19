# Issue #11 验收证据（仅证据分支，不进入代码主仓）

- 证据时间：2026-12-19T19:31:34+08:00
- 代码基线：origin/beta @ 10d422d；功能提交：8bcb83b
- 根目录构建：
pm run build:h5 EXIT=0；
pm run build:app EXIT=0（PowerShell 7.7.1）
- H5 入口巡检：覆盖 23 个路由入口（其中 `edit`、`security` 入口实际落到登录页，不按 23 个独立业务页统计）；全部入口 pageErrors=0、consoleErrors=0、httpErrors=0、overflowX=false、brokenImg=0
- 观察点接口：GET /api/spots/1 返回 HTTP 200（泉州洛阳桥红树林滩涂，旧问题已由主控修复）
- 静态资源：pps/client/static/ 1.958 MiB（<2.0 MiB）
- Android 真机：待人工配合（当前环境无 Android 真机/adb 与可确认的 DCloud 云打包登录态）；PR 保持 Draft

## 截图
- screenshots/tools-before-after.png：AI 工具调用轨迹，修复前后（深海流光 + 静谧深渊）
- screenshots/sources-before-after.png：联网参考来源，修复前后
- screenshots/actions-before-after.png：快捷跳转与操作，修复前后

截图方式：H5 手机窄屏 360px 宽、@2x、无头 Edge；通过页面原生消息渲染路径注入长摘要/长 URL 的模拟会话数据，非线上真实 LLM 响应。