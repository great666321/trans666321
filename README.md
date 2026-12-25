# trans666321 翻译工具

- 线上：https://trans666321.pages.dev （Cloudflare Pages，`_worker.js` 高级模式）
- 玻璃 UI、小字体（13px）；仅谷歌免费接口由 Pages 服务器转发，浏览器无需代理、无需密钥。
- 导航：页面顶部链接导航 nav666321、主页 home666321、监控 uptime666、健康检查。

## 监控说明
- 健康检查：`GET /api/health` 应返回 `{"ok":true,"engines":["google"]}`
- 翻译自检：`GET /api/translate?q=hello&to=zh-CN`，`google` 有译文。
- 建议在 uptime666 加入首页与 `/api/health`，5 分钟间隔，连续失败告警。免费上游可能限流。
