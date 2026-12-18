# Tabletop Game Lab · 桌游实验室（GitHub Pages 版）

学校桌游社团主页。当前部署在 GitHub Pages：

**https://raycao0508.github.io/flip7-qinglan/**

## 目录结构

```
/
├── index.html              # 社团主页 + 桌游列表
├── login.html              # 登录
├── register.html           # 注册（用户名 + 密码，无需邮箱）
├── account.html            # 我的账号 / 修改密码
├── admin.html              # 管理员后台（用户管理 + 桌游管理）
├── flip7.html              # 旧链接跳转到 games/flip7/
├── assets/
│   ├── site.css
│   ├── site.js             # API 封装、导航栏
│   └── config.js           # 后端 API 地址（window.TGL_API_BASE）
└── games/flip7/index.html  # Flip 7 · 清澜版（含 MQTT 联机）
```

## 账号系统

GitHub Pages 只能托管静态网页，注册/登录/管理员后台使用免费后端：

- 后端 API 已部署：**https://tabletopgamelab.pages.dev**（Cloudflare Pages + D1）
- `assets/config.js` 中的 `window.TGL_API_BASE` 已指向该地址；登录使用 Bearer Token，跨域调用。
- 后端源码在另一个仓库 `tabletopgamelab`。
- 初始管理员：用户名 `raycao0508`（登录后请立刻修改密码）。

## 更新 Flip 7

开发文件在上一级 `flip7.html`，修改后复制到 `games/flip7/index.html`（并保留返回主页的链接）。
