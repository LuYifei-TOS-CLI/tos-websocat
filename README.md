# websocat for TerraMaster TOS

在终端运行 websocat，给自己的 WebSocket 服务发送消息并查看响应。上游开发者为 Vitaly Shukela，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。在 Release 中下载设备架构对应的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-websocat/releases)

```sh
websocat wss://nas.example.net/events
```

## 来源

Deb 使用已校验的上游 Linux 可执行文件，随包分发上游许可证。 [官方 Release](https://github.com/vi/websocat/releases/tag/v1.14.2) · [对应版本源码](https://github.com/vi/websocat/tree/v1.14.2)
