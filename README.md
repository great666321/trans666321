# trans666321 翻译工具

- 线上：https://trans666321.pages.dev （Cloudflare Pages，`_worker.js` 高级模式）
- 玻璃 UI、小字体（13px）；谷歌/微软免费接口由 Pages 服务器转发，浏览器无需代理、无需密钥。
- 导航：页面顶部链接导航 nav666321、主页 home666321、监控 uptime666、健康检查。

## 监控说明
- 健康检查：`GET /api/health` 应返回 `{"ok":true,"service":"trans666321"}`
- 翻译自检：`GET /api/translate?q=hello&to=zh-CN&engine=both`，`google`/`microsoft` 至少一项有译文。
- 建议在 uptime666 加入首页与 `/api/health`，5 分钟间隔，连续失败告警。免费上游可能限流，单引擎失败时显示另一引擎结果。
