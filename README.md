# 拾光笔记 · 个人博客

一个纯静态的个人博客页面，可直接托管在 GitHub Pages。

## 文件说明

- `index.html` — 博客首页（单文件，内嵌样式，无需构建）
- `.nojekyll` — 告诉 GitHub Pages 不要用 Jekyll 处理

## 部署到 GitHub Pages

### 方式一：用户站点（推荐，网址最短）

1. 在 GitHub 新建仓库，仓库名必须是 `<你的用户名>.github.io`
2. 把本目录的所有文件推送到该仓库的 `main` 分支
3. 打开仓库的 **Settings → Pages**
4. **Source** 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存
5. 等待 1~2 分钟，访问 `https://<你的用户名>.github.io`

### 方式二：项目站点（网址带仓库名）

1. 新建任意名字的仓库，例如 `my-blog`
2. 推送文件到 `main` 分支
3. **Settings → Pages** 里同样设置 `main` / `/ (root)`
4. 访问 `https://<你的用户名>.github.io/my-blog/`

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 自定义

- 修改博客名、文章、简介：直接编辑 `index.html` 里的文字
- 绑定自定义域名：在仓库 **Settings → Pages → Custom domain** 里填写，并在域名服务商处配置 CNAME
