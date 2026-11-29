---
title: 安装QQ
subSidebar: false
id: install-qq
---

挑一个喜欢的
---

本项目符合 [OneBot](https://github.com/howmanybots/onebot) 标准，可基于以下项目与机器人框架/平台进行交互

| 项目地址 | 平台 | 核心作者 | 文档 |
| :---: | :---: | :---: | :---: |
| [LLOneBot](https://github.com/LLOneBot/LLOneBot) | NTQQ | linyuchen | [文档](https://llonebot.github.io/zh-CN/guide/getting-started) |
| [Napcat](https://github.com/NapNeko/NapCatQQ) | NTQQ | NapNeko | [文档](https://napneko.github.io/zh-CN/guide/getting-started) |
| [Lagrange.Core](https://github.com/LagrangeDev/Lagrange.Core) |  | LagrangeDev/Linwenxuan04 | [文档](https://github.com/LagrangeDev/Lagrange.Core/blob/master/README_zh.md)

:::tip ws

8080是真寻默认端口

反向ws地址：`ws://127.0.0.1:8080/onebot/v11/ws`

:::

## 正向 WebSocket（真寻主动连接协议端）

如果你希望由真寻主动连接 OneBot 实现（而不是协议端连入真寻），使用 `ONEBOT_V11_WS_URLS`。这是 OneBot 语境下的「正向 WebSocket」/ NoneBot 适配器语境下的「Forward WebSocket（客户端）」，与上面的 `ws://127.0.0.1:8080/onebot/v11/ws`（协议端连入真寻）方向相反。

在项目根目录的 `.env.dev`（或当前环境对应的 `.env.*`）中添加：

```env
DRIVER=~fastapi+~httpx+~websockets
ONEBOT_V11_WS_URLS=["ws://127.0.0.1:6700/ws"]
# 协议端设置了 AccessToken 时必填，且与协议端一致
ONEBOT_ACCESS_TOKEN="your-access-token"
```

- `ONEBOT_V11_WS_URLS` 是 OneBot V11 适配器提供的配置项（别名 `onebot_v11_ws_urls`），可填多个地址，例如 `["ws://127.0.0.1:6700/ws", "ws://127.0.0.1:6701/ws"]`。
- 地址必须指向协议端提供的 **WebSocket 服务端（正向 WS）**，由协议端向真寻推送 OneBot V11 事件；具体路径以 NapCat / Lagrange / LLOneBot 等协议端的「正向 WS 服务端」配置为准，不要照抄上面的 8080 反向 WS 地址。
- `DRIVER` 需包含 `websockets`（`.env.example` 默认值 `~fastapi+~httpx+~websockets` 已包含），否则不会启用客户端连接驱动。
- 修改后重启真寻生效；该配置在启动时读取，不支持热重载。
- 同一 QQ 账号建议在「协议端连入真寻」与「真寻连协议端」中二选一，同时启用可能导致重复事件或连接冲突。

:::caution 方向不要接反

`ONEBOT_V11_WS_URLS` 不能填另一个机器人框架暴露的「反向 WS 服务端」地址（例如某些框架的 `ws://host:port/OneBotv11`）。这类端点本身在等协议端连入，会把你的连接当成协议端，不会向真寻推送事件。现象是 TCP 已建立连接，但日志始终没有 `OneBot V11 | Bot <QQ号> connected`，也收不到任何消息。

:::

:::tip 验证与排障

连接成功后，日志应出现 `nonebot | OneBot V11 | Bot <QQ号> connected`。若始终没有，请确认协议端在连上后发送了 `meta_event.lifecycle` 且 `sub_type` 为 `connect` 的事件：OneBot V11 适配器在收到该事件前不会创建 Bot，也不会处理任何消息事件。

:::
