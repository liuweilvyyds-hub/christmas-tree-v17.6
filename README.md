# Christmas Tree v17.6.5

手势控制的 3D 粒子圣诞树静态网页，运行入口为 `index.html`。

## 本地预览

需通过本地 HTTP 服务打开页面，浏览器才能授权摄像头。例如：

```powershell
python -m http.server 8123
```

然后访问 `http://localhost:8123/`。手势识别需要摄像头权限和可访问 jsDelivr、Google 模型资源的网络。

## 交互

- 张开手掌散开粒子，握拳聚合圣诞树，捏合抓取照片。
- 使用鼠标拖拽旋转，也可用空格、Z、X 和方向键操作。
- 推送到 `main` 后由 GitHub Actions 自动部署到 GitHub Pages。

## 上游

本页面源自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)，已保留页面源码并注明来源。上游仓库未声明开源许可证。
