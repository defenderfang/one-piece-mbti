# 如何把海贼王 MBTI 测试发布到网上

本项目只有一个 `index.html`，属于**纯静态网站**，可免费托管。任选下面一种方式即可（推荐方式 1，最快）。

---

## 方式 1：Netlify 拖拽上传（推荐，约 2 分钟）

1. 打开 [https://app.netlify.com/drop](https://app.netlify.com/drop)（可用 Google / GitHub 注册免费账号）
2. 把整个文件夹 `one-piece-mbti` **拖进网页**（或只拖 `index.html` 也行）
3. 等待上传完成，会得到一个随机网址，例如：`https://random-name-123.netlify.app`
4. 在 Netlify 后台可改站点名：**Site configuration → Domain management → Options → Edit site name**

无需安装 Git，国内一般可访问（偶发慢可换方式 2）。

---

## 方式 2：Cloudflare Pages（免费、稳定）

1. 注册 [https://dash.cloudflare.com](https://dash.cloudflare.com)
2. 左侧 **Workers & Pages** → **Create** → **Pages** → **Upload assets**
3. 上传本文件夹内所有文件（至少包含 `index.html`）
4. 部署完成后获得 `https://你的项目名.pages.dev` 地址

---

## 方式 3：GitHub Pages（适合会 Git 的用户）

1. 安装 [Git for Windows](https://git-scm.com/download/win)
2. 在 GitHub 新建仓库（如 `one-piece-mbti`），把本文件夹推上去
3. 仓库 **Settings → Pages → Build and deployment → Source** 选 **Deploy from a branch**
4. Branch 选 `main`，文件夹选 `/ (root)`，保存
5. 几分钟后访问：`https://你的用户名.github.io/one-piece-mbti/`

---

## 方式 4：Gitee Pages（国内访问较快）

1. 注册 [https://gitee.com](https://gitee.com)，新建仓库并上传 `index.html`
2. 仓库 **服务 → Gitee Pages** → 启动（个人版按 Gitee 当前规则操作）
3. 使用分配的 `*.gitee.io` 域名分享

---

## 分享前检查

- 用浏览器打开线上地址，完整做一遍 8 道题，确认结果页正常
- 手机浏览器也试一次（页面已做响应式）
- 复制结果按钮需要 **HTTPS** 才能稳定用剪贴板；上述平台默认都是 HTTPS

---

## 自定义域名（可选）

在 Netlify / Cloudflare / GitHub Pages 后台都可绑定自己的域名（需已购买域名并在 DNS 添加记录）。
