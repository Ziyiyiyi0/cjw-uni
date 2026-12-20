# 创·校园官网

创·校园（原乐智校园）官方展示站点。纯静态 HTML / CSS / JavaScript，无构建步骤，可直接部署到 Gitee Pages。

## 页面内容

- 品牌首页：创·校园、校园生活一站式服务
- 核心功能：热水、电费助手、洗衣
- Android 安装包下载：`downloads/chuang-campus-4.1.0.apk`
- 关于与反馈：winoscaac@qq.com

## 本地预览

```bash
cd ChuangCampusWebsite
python3 -m http.server 8080
```

访问 `http://localhost:8080/`。

## 目录结构

```text
.
├── index.html
├── assets/
│   ├── app.js
│   ├── app-logo.png
│   ├── favicon.png
│   ├── logo-mark.png
│   └── styles.css
├── downloads/
│   └── chuang-campus-4.1.0.apk
└── README.md
```

## 发布到 GitHub Pages

1. 在 GitHub 创建公开仓库。
2. 推送本目录内容到默认分支（`main`）。
3. 进入仓库 **Settings → Pages**。
4. Source 选择 `Deploy from a branch`，分支选择 `main`、目录选择 `/ (root)`，保存。
5. 访问 `https://<用户名>.github.io/<仓库名>/`。

> 仓库根目录的 `.nojekyll` 文件用于关闭 Jekyll 构建，确保 `assets/`、`downloads/` 等目录原样发布。

## 发布到 Gitee Pages

1. 在 Gitee 创建公开仓库。
2. 推送本目录内容到默认分支。
3. 进入仓库 **服务 → Gitee Pages**。
4. 部署分支选择默认分支，部署目录选择根目录，点击启动。
5. 访问 `https://<用户名>.gitee.io/<仓库名>/`。

## 修改指南

- 站点标题与文案：`index.html`
- 配色与排版：`assets/styles.css` 顶部的 `:root` 变量
- 图片：`assets/logo-mark.png`、`assets/app-logo.png`、`assets/favicon.png`
- 安装包：替换 `downloads/` 中的 APK，并同步更新 `index.html` 里的下载链接与版本号

## 版权与反馈

- Copyright © CJXz
- 为解决大学生App冗余而生
- 反馈邮箱：winoscaac@qq.com
