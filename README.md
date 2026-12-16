# Flip 7 · 清澜版 —— 部署说明

这是一个**纯前端单文件网页游戏**，只需要把 `index.html` 放到支持静态托管的网站上，任何人就能通过网址访问。

- 主文件：`index.html`（就是游戏本体，单文件）
- 无需后端服务器、无需数据库（联机用的是公共 MQTT 代理）
- 外部依赖只有 2 个 CDN 脚本（anime.js、mqtt.js），已在上线时自动加载

---

## 方法一：Cloudflare Pages 拖拽上传（最简单，推荐）

1. 打开 <https://pages.cloudflare.com/>，注册/登录免费账号。
2. 点击 **Create a project / 创建项目** → 选择 **Direct Upload / 直接上传**（或 Pages → Upload assets）。
3. 把整个 `flip7-site` 文件夹（或里面的 `index.html`）拖进去。
4. 部署成功后，你会得到一个 `https://xxx.pages.dev` 的网址，**发给任何人就能访问**。
5. 之后想更新游戏：在项目里重新上传新的 `index.html` 即可。

## 方法二：Netlify Drop（拖拽即部署）

1. 打开 <https://app.netlify.com/drop>。
2. 把 `flip7-site` 文件夹拖进页面。
3. 几秒后得到 `https://xxx.netlify.app` 网址，直接分享。

## 方法三：GitHub Pages（适合长期维护/改代码）

1. 在 GitHub 新建一个仓库（比如 `flip7-qinglan`）。
2. 把 `flip7-site/index.html` 上传到仓库根目录（文件名必须叫 `index.html`）。
3. 进入仓库 **Settings → Pages**。
4. 在 **Build and deployment** 里选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
5. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/flip7-qinglan/`。

## 方法四：自有服务器 / 云主机

把 `index.html` 放到 Nginx / Apache 的网站根目录即可，例如：

```bash
scp flip7-site/index.html user@你的服务器:/var/www/html/index.html
```

并建议给网站配置 **HTTPS**（Let's Encrypt 免费证书）。浏览器在 HTTPS 页面下才能正常连接安全的 `wss://` 联机服务。

---

## 上线后需要注意

1. **联机走公共 MQTT 代理 `broker.emqx.io`**（`index.html` 里 `mqttClient = window.mqtt.connect(...)` 两处，以及 `mqttPublish` 里的话题前缀 `flip7/`）。
   - 公共代理免费、无需后端，适合朋友间/班级内玩；
   - 如果将来要正式运营、玩家人数多或要求稳定，建议换成**自己的 MQTT 服务**（如 EMQX Cloud、HiveMQ Cloud 免费套餐，或自建 EMQX/Mosquitto），把两处连接地址改成你自己的 `wss://你的地址:端口/mqtt` 即可。
2. **网站必须使用 HTTPS**（Cloudflare Pages / Netlify / GitHub Pages 都会自动提供 HTTPS），否则公共 MQTT 的 `wss://` 连接可能失败。
3. 联机模式是**房主建房间 → 分享 5 位房间号 → 其他人输入加入**；建议使用 Chrome / Edge / Safari 最新版浏览器。
4. 更新游戏时：改 `flip7.html`（开发文件）后，复制覆盖 `flip7-site/index.html`，再重新上传部署。
