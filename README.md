# flappy-studio

整蛊游戏批量生产工作台。上传图片、填表单、点生成，每个游戏独立链接。

- 工作台：`https://flappy-studio.lyrnox.com`（Basic Auth，密码见 `worker/.studio-pass`，不进仓库）
- 游戏地址：`https://flappy-studio.lyrnox.com/g/<代号>/`

## 结构

```
worker/
  src/index.js    Worker 主程序（路由 / API / 鉴权 / 游戏注入 / KV）
  studio.html     工作台 UI
  game.html       参数化游戏模板（由 flappy-dot 的 index.html 生成）
  deploy.py       部署脚本（Cloudflare API，multipart 一次上传）
  seed.py         默认素材写入 KV
  .studio-pass    工作台密码（gitignored，600 权限）
```

## 部署

```bash
cd worker
./seed.py      # 首次：默认素材进 KV
./deploy.py    # 上传 Worker（含 bindings）
```

## 可配置项

标题、副标题、结算标题/副标题、计分标签、最佳标签、重开/回首页按钮文案、
白天/黑夜强调色；可替换素材：人物大头、上下抓手、草地、手机、跳跃音效。
未上传的素材自动回退默认。

## 部署经验（2026-10-10）

- 此 VM 经 egress 代理的 multipart 经 httpbin 实测**不会**被改写；
  当天的 401 是第一版 deploy.py 自己拼的 multipart 畸形导致 metadata 丢失。
- multipart 上传 service-worker 格式时，metadata 必须带 `"body_part": "script"`，
  且脚本 part 的 name 要与之对应；否则报 10021。
- 单文件 `PUT`（`application/javascript`）只接受 service-worker 语法，
  有 `export` 会报 `Unexpected token 'export'`。
- `/settings` PATCH 不接受 `application/json`（415），bindings 走上传时的 metadata。
