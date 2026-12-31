# creator-publish

CreatorHub 对外发布仓库（公开）：存放**在线使用指南**、**远程公告**与**安装包 / 更新清单**。
源码不在此仓库中，客户端只与本仓库通信（公告、检查更新、下载安装包）。

## 对外地址

| 内容 | 地址 |
| --- | --- |
| 在线使用指南 | https://zqr0564.github.io/creator-publish/guide/ |
| 平台指南 | https://zqr0564.github.io/creator-publish/guide/douyin/ （`xhs` `rednote` `kuaishou` `shipinhao` `tiktok` `bilibili` `instagram` `twitter` `facebook` `youtube` 同理） |
| 在线体验（静态演示） | https://zqr0564.github.io/creator-publish/ |
| 远程公告（客户端拉取） | https://zqr0564.github.io/creator-publish/announcements.json |
| 安装包与更新说明 | https://github.com/zqr0564/creator-publish/releases |

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `index.html`、`app.js`、`demo-api.js`、`workbench.js` 等 | 在线体验页面（静态演示，不需要后端） |
| `guide/` | 使用指南：总手册 `guide/index.html` + 11 个平台子页 + 脱敏截图 `guide/images/` |
| `announcements.json` | 远程公告（客户端内置兜底之外的在线公告源） |
| `sitemap.xml`、`robots.txt`、`.nojekyll` | GitHub Pages 站点文件 |
| `LICENSE` | 原项目许可协议与版权声明 |

## 维护方式

- **站点**：由私有源码仓库执行 `python preview/build_preview.py _site` 生成后，将 `_site` 内容覆盖到本仓库根目录并推送；GitHub Pages 从 `main` 分支根目录发布（`Deploy from a branch`），无需 Actions。
- **公告**：修改根目录 `announcements.json` 并推送，约 30 分钟内客户端会重新拉取。顶层字段 `schema_version / seq / revision / updated_at / auto_popup / items[]`；`seq` 递增、`updated_at` 更新后客户端才会认为有新公告。
- **发版**：在 Releases 中发布正式版（非 draft / prerelease），tag 形如 `v0.14.2`，资产命名：
  - `CreatorHub-Setup-0.14.2-windows-x64.exe`（必需）
  - `SHA256.txt`（每行 `<sha256小写>  <文件名>`，建议提供）
  - `CreatorHub-Update-0.14.2-windows-x64.json`（可选，支持文件级更新与断点续传）
  - `CreatorHub-Delta-0.14.1-to-0.14.2-windows-x64.zip`（可选，增量包）

## 版权与许可

CreatorHub 及其文档、界面素材的版权归原作者所有；本仓库保留原项目 `LICENSE` 与来源说明，仅作为已获授权的发布与文档托管用途。
