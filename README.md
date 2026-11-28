<div align="center">

# flappy-studio

**整蛊游戏批量生产平台 —— 传图、填表、点一下，就产出一个可分享的独立小游戏。**

![Language](https://img.shields.io/badge/language-HTML-e34f26?style=flat-square)
![Runtime](https://img.shields.io/badge/runtime-Cloudflare%20Workers-f38020?style=flat-square)
![Storage](https://img.shields.io/badge/storage-Cloudflare%20KV-f38020?style=flat-square)

</div>

## 简介

flappy-studio 是一个整蛊向小游戏的批量生产工作台。运营者只需在网页工作台里上传图片素材、填写文案与主题色，点击「一键生成」，即可得到一个独立链接（`/g/<代号>/`）的定制版小游戏，发给朋友开整。

所有版本配置与素材都存放在 Cloudflare KV 中，游戏由 Worker 在访问时把配置注入统一的游戏模板实时渲染，无需为每个版本单独部署。工作台与接口由 Basic Auth 保护，密码保存在本地、不进仓库。

## ✨ 功能特性

- **一键生成版本**：上传素材 + 填写表单，提交即得到独立游戏链接，代号（slug）唯一。
- **文案全面可定制**：游戏标题、副标题、结算标题/副标题、计分标签、最佳记录标签、重开与首页按钮文案。
- **双主题配色**：白天强调色、黑夜强调色可分别设定，游戏内随场景切换。
- **可替换素材**：人物大头、上下抓手、地面草地、装饰手机、跳跃音效；未上传的素材自动回退到默认值。
- **版本管理**：工作台列出全部已生成版本（按创建时间倒序），支持右键查看与一键删除。
- **素材安全校验**：代号限小写字母/数字/横线（2–32 位），单文件上限 4 MB，非法输入直接拒绝。
- **轻量单文件游戏**：HTML5 Canvas 实现，触屏/鼠标均可操作，自带音效与静音按钮。

## 🧱 技术栈与架构

- **运行时**：Cloudflare Workers（service-worker 语法），单脚本承载工作台、API 与游戏渲染。
- **存储**：Cloudflare KV —— `v:<slug>` 存版本配置（JSON），`a:<slug>:<name>` 存版本素材，`a:default:<name>` 存默认素材。
- **前端**：原生 HTML/CSS/JavaScript，游戏为 Canvas 绘制，无框架、无构建步骤。
- **部署**：Python 脚本（`urllib`）直连 Cloudflare API；`deploy.py` 在构建时把 `studio.html`、`game.html` 内联进 Worker 脚本，并通过一次 multipart 上传脚本与绑定（`KV`、`STUDIO_PASSWORD`）。

### 主要路由

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/` | 工作台 UI（Basic Auth） |
| POST | `/api/variants` | 创建版本（multipart） |
| GET | `/api/variants` | 版本列表 |
| DELETE | `/api/variants/:slug` | 删除版本及其素材 |
| GET | `/g/:slug/` | 游戏页（注入配置） |
| GET | `/g/:slug/a/:name` | 素材（KV，缺省回退默认） |

## 🚀 快速开始

### 前置条件

- 一个 Cloudflare 账户，已创建 Worker 所用的 KV 命名空间。
- Python 3，并能访问 Cloudflare API（凭据由环境注入）。
- 在 `worker/deploy.py`、`worker/seed.py` 中配置正确的 `ACCOUNT` 与 `KV_ID`。

### 部署

```bash
cd worker
./seed.py      # 首次：把默认素材写入 KV（a:default:*）
./deploy.py    # 上传 Worker（内联 HTML + 绑定 KV / STUDIO_PASSWORD）
# 预演而不实际部署：
./deploy.py --dry-run
```

说明：

- 首次 `deploy.py` 会生成工作台密码并写入 `worker/.studio-pass`（`600` 权限、已 gitignore）；请妥善保管，它同时被注入为 Worker 的 `STUDIO_PASSWORD` 绑定。
- `seed.py` 默认从 `~/workspace/flappy-dot/assets` 读取默认素材，可通过第一个参数指定其它目录。
- 部署成功后访问 Worker 域名根路径，使用上面的密码登录工作台。

## 📂 目录结构

```
worker/
  src/index.js    Worker 主程序：路由 / API / Basic Auth / 配置注入 / KV
  studio.html     工作台 UI（表单、素材上传、版本列表）
  game.html       参数化游戏模板（占位符由 Worker 运行时注入）
  deploy.py       部署脚本：内联 HTML、multipart 上传脚本与绑定
  seed.py         默认素材写入 KV
  .studio-pass    工作台密码（gitignored，600 权限）
```

## 📄 许可与致谢

- 本仓库暂未附带 `LICENSE` 文件，未声明开源许可证；使用与分发前请与作者确认。
- 游戏模板基于 `flappy-dot` 项目的 `index.html` 演进而来，特此致谢。
