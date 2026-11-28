# 项目状态

- 2026-11-28：找到并下载 `Hwescon/christmas-tree-v17.6`，选择其单文件手势控制版本作为部署内容。
- GitHub Actions Pages 工作流运行成功，公开页面返回 HTTP 200。
- 页面运行依赖 Three.js、MediaPipe、Google 模型和字体 CDN，手势功能需要 HTTPS 下的摄像头权限。
- 2026-11-28：修复默认 “JOYEUX NOEL” 示例卡片不能删除的问题。卡片已列入“管理照片”，删除状态保存在当前浏览器；GitHub Pages 新版本已验证包含修复。
- 手势识别尚未在本机摄像头上实测，需用户打开页面并授权摄像头后体验。
