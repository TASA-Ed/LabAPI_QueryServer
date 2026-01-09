# LabAPI_QueryServer

[![GitHub release](https://flat.badgen.net/github/release/TASA-Ed/LabAPI_SuicideCommand)](https://github.com/TASA-Ed/LabAPI_SuicideCommand/releases)
[![LabAPI Version](https://flat.badgen.net/static/LabAPI/v1.1.4)](https://github.com/northwood-studios/LabAPI)
[![License](https://flat.badgen.net/github/license/TASA-Ed/LabAPI_SuicideCommand/)](https://github.com/TASA-Ed/LabAPI_SuicideCommand/blob/master/LICENSE)

A LabAPI plugin that launches a local HTTP query server for querying game round information.

一个 LabAPI 插件，可以启动一个本地 HTTP 查询服务器，用于查询游戏回合信息。

## Use / 使用

Download LabAPI_QueryServer_x64.dll from Releases and place it in `%appdata%\SCP Secret Laboratory\LabAPI\plugins\<port>`.

从 Releases 中下载 LabAPI_QueryServer_x64.dll 并放入 `%appdata%\SCP Secret Laboratory\LabAPI\plugins\<port>`。

All done!

大功告成！

## Config / 配置

| Configuration Item | Default value | Description |
|--------|--------|------|
| query_server_port | 0 | The port listened to by HttpListener. When set to 0, it defaults to listening on the LocalAdmin (server) port. |
| query_server_host | 127.0.0.1 | The address monitored by HttpListener. When monitoring all addresses, set it to *. |
| query_server_debug | false | Debug mode: When enabled, it outputs information for each request. |

| 配置项 | 默认值 | 介绍 |
|--------|--------|------|
| query_server_port | 0 | HttpListener 监听的端口，为 0 时默认监听 LocalAdmin （服务端）的端口。 |
| query_server_host | 127.0.0.1 | HttpListener 监听的地址，监听所有时应设置为 * 。 |
| query_server_debug | false | Debug 模式，开启后会输出每个请求的信息。 |
