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

## 账号系统说明

GitHub Pages 只能托管静态网页，**不能执行后端代码**，所以注册/登录/管理员后台需要接一个免费后端 API：

- 后端代码在另一个仓库 `tabletopgamelab` 中（Cloudflare Pages Functions + D1）。
- 部署后，把后端地址填进 `assets/config.js` 的 `window.TGL_API_BASE`（例如 `https://tabletopgamelab.pages.dev`）即可。
- 在未配置后端之前：主页桌游列表会显示 Flip 7（内置兜底），Flip 7 可正常游玩，但注册/登录/管理后台不可用。

## 更新 Flip 7

开发文件在上一级 `flip7.html`，修改后复制到 `games/flip7/index.html`（并保留返回主页的链接）。
