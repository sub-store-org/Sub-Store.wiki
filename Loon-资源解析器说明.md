## 配置方式

配置文件 `[General]` 部分添加

`resource-parser = https://github.com/sub-store-org/Sub-Store/releases/latest/download/sub-store-parser.loon.min.js`

然后更新外部资源

## 支持参数

- `includeUnsupportedProxy`

参考 [链接参数说明](https://github.com/sub-store-org/Sub-Store/wiki/%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E) 中的同参数说明

一般来说 Sub-Store 会自动读取 Loon 运行环境的 `build`, 无需手动设置

- `resourceUrlOnly`

仅使用远程资源, 忽略 Loon 自身解析数据. 因为有些小学生机场主不给 Loon 下发支持的协议, 可以开这个尝试.
⚠️ 订阅链接尽量用通用链接或会下发协议的链接
比如你已经支持小学生机场主不给 Loon 下发支持的协议了, 你就别用机场后台的 Loon 专用链接...

- `ua`

拉取订阅时使用的 User-Agent. 默认为 `clash.meta/v1.19.16`. 有些小学生机场主不给下发支持的协议, 可以尝试设置为别的 User-Agent
⚠️ 订阅链接尽量用通用链接或会下发协议的链接
比如你已经支持小学生机场主不给 Loon 下发支持的协议了, 你就别用机场后台的 Loon 专用链接...

- `timeout`

拉取订阅请求超时, 单位 `ms`


截图参考:
![IMG_190FF6EE6706-1](https://github.com/user-attachments/assets/812dc011-8a82-4091-8a22-21930aaf6767)


