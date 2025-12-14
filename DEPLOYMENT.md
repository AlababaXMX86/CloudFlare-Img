# CloudFlare ImgBed 部署到 GitHub 并上线使用（Cloudflare Pages）

## 一、准备工作
- 一个 GitHub 账号（用于托管代码）
- 一个 Cloudflare 账号（用于 Pages 部署与绑定存储）
- 在 Cloudflare 侧创建并准备以下资源：
  - KV Namespace：绑定名 `img_url`
  - R2 Bucket：绑定名 `img_r2`
  - （可选）D1 Database：绑定名 `img_d1`

> 说明：v2.0 起，绝大多数配置迁移到管理端的「系统设置」页面。Telegram 渠道的 `TG_BOT_TOKEN`、`TG_CHAT_ID` 仍可通过环境变量兼容旧版本。

## 二、将代码托管到你的 GitHub
- 在 GitHub 上 Fork 本仓库，或把本目录推送到你自己的仓库。
- 默认分支建议使用 `main`。

## 三、Cloudflare Pages 在线部署（推荐）
1. 在 Cloudflare 控制台创建 Pages 项目，选择「连接到 GitHub 仓库」，关联你刚托管的仓库。
2. 在 Pages 项目「设置 -> 构建」中，将「构建命令」填写为 `npm install`（v2.0 要求）。
3. 输出目录留空或使用仓库根目录（本项目为静态资源 + Functions）。
4. 在 Pages 项目「设置 -> 环境变量」中添加：
   - `TG_BOT_TOKEN`（必填以启用 Telegram 上传）
   - `TG_CHAT_ID`（必填以启用 Telegram 上传）
   - `dev_mode`（可选，设为 `false` 以启用缓存清理逻辑）
5. 在 Pages 项目「设置 -> 绑定」中，创建并绑定：
   - KV：名称 `img_url`
   - R2：名称 `img_r2`
   - （可选）D1：名称 `img_d1`
6. 触发构建并部署，完成后将得到你的线上访问域名。

## 四、使用 GitHub Actions 部署到 Pages（可选方案）
本仓库已包含 `.github/workflows/cloudflare-pages.yml`。如需使用该方式：
1. 在你的 GitHub 仓库设置里添加 Secrets：
   - `CLOUDFLARE_API_TOKEN`（具有 Pages 发布权限）
   - `CLOUDFLARE_ACCOUNT_ID`
   - `CLOUDFLARE_PAGES_PROJECT`（你的 Pages 项目名）
2. 推送到 `main` 分支后，工作流会自动执行并发布。

> 注意：资源绑定（KV、R2、D1）与环境变量仍需要在 Cloudflare Pages 项目设置里完成。

## 五、本地验证（可选）
安装依赖后可本地运行开发服务器：
```
npm install
npm start
```
开发模式会使用本地 Miniflare 并创建持久化目录 `./data`，默认在 `http://127.0.0.1:8080` 访问。

## 六、上线后的初始化配置
- 访问你的 Pages 域名并进入管理端（例如 `/adminLogin`），完成「系统设置」中的各项配置：
  - 上传渠道（Telegram、Cloudflare R2、S3）
  - 安全设置（鉴权、审核、白名单/域名限制）
  - 页面与其他设置
- 设置完成后即可在「上传页面」开始使用。

## 七、必要绑定与变量速查
- KV 绑定：`img_url`
- R2 绑定：`img_r2`
- D1 绑定：`img_d1`（可选）
- 环境变量：`TG_BOT_TOKEN`、`TG_CHAT_ID`、`dev_mode`

## 八、常见问题
- 部署失败或上传不可用：检查是否已正确创建并绑定 KV/R2；Telegram 变量是否已设置。
- 兼容性警告：本仓库包含 `wrangler.toml` 的 `compatibility_date`，如需更新请根据 Cloudflare 文档调整。

