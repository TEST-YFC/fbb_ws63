---
html_theme.sidebar_secondary.remove: true
---

# BLE Mesh 组网

BLE Mesh 组网提供 BLE Mesh 协议栈的组网管理 API，覆盖协议栈使能、配置管理、消息收发、心跳、模型、配网与密钥安全。

- [Common](common.md) — 公共常量、网络缓冲解析工具
- [Config](config.md) — 默认 TTL、消息传输与中继参数、组订阅管理
- [Errcode](errcode.md) — BLE Mesh 错误码定义
- [Heartbeat](heartbeat.md) — 心跳消息发布与订阅管理
- [Manager](manager.md) — 协议栈使能、去使能与状态查询
- [Message](message.md) — Mesh 消息与 beacon 收发管理
- [Model](model.md) — 模型信息获取与版本更新
- [OTA](ota.md) — 固件升级标记、固件信息与升级状态管理
- [Prov](prov.md) — 配网流程与配网链路管理
- [SM](sm.md) — 应用密钥与设备密钥管理

```{toctree}
:hidden:
:titlesonly:
:maxdepth: 1

Common <common>
Config <config>
Errcode <errcode>
Heartbeat <heartbeat>
Manager <manager>
Message <message>
Model <model>
OTA <ota>
Prov <prov>
SM <sm>
```
