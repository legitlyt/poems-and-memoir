# 古韵心声 — GitHub Pages 部署包

本目录包含静态网站入口 `index.html`，适用于 GitHub Pages。

## 部署
1. 在 GitHub 创建一个新仓库，例如 `guyunxinsheng`。
2. 如果使用 GitHub Free，仓库需要设为 Public 才能使用 GitHub Pages。
3. 将本目录中的全部文件上传到仓库根目录（确保 `index.html` 位于根目录）。
4. 打开仓库 Settings → Pages。
5. 在 Build and deployment 中选择 Deploy from a branch；Branch 选择 `main`，目录选择 `/(root)`，保存。
6. 等待 GitHub Pages 部署完成，网址通常为 `https://<用户名>.github.io/guyunxinsheng/`。

## 重要隐私说明
- 页面 HTML 已包含 `noindex,nofollow,noarchive`，用于请求搜索引擎不要收录；这不是访问控制，也不能保证搜索引擎一定不收录。
- GitHub Pages 发布的网站是互联网上可访问的公开网页。GitHub Free 的 Pages 需要公开仓库；即使某些付费方案允许私有仓库，发布出来的网站仍然可能是公开可访问的。
- 因此不要上传身份证明、住址、联系方式等敏感个人信息，也不要把“未公开分享网址”当成密码保护。
- 本原型新增的作品保存在当前浏览器 localStorage 中，不会跨设备同步，也不是正式的多人编辑系统。

## 更新网站
修改 `index.html` 后，将更新后的文件上传并提交到 `main` 分支，GitHub Pages 会自动重新部署。
