## 新版 Loon 3.5.0(969)及以上版本的资源解析器插件

[`https://raw.githubusercontent.com/sub-store-org/Sub-Store/master/config/Loon-parser.plugin`](https://raw.githubusercontent.com/sub-store-org/Sub-Store/master/config/Loon-parser.plugin)

<img width="248" height="224" alt="image" src="https://github.com/user-attachments/assets/efc4b803-528c-4a96-9e1f-880cdc592284" />


## 旧版资源解析器配置方式

配置文件 `[General]` 部分添加

`resource-parser = https://github.com/sub-store-org/Sub-Store/releases/latest/download/sub-store-parser.loon.min.js`

然后更新外部资源

## 支持参数

- `resourceUrlOnly`

仅使用远程资源, 忽略 Loon 自身解析数据. 因为有些小学生机场主不给 Loon 下发支持的协议, 可以开这个尝试.

- `ua`

拉取订阅时使用的 User-Agent. 默认类似这样 `clash.meta/v1.19.16`, 会随版本发布自动变成最新的 mihomo release 版本. 有些小学生机场主不给下发支持的协议, 可以尝试设置为别的 User-Agent, 例如 `v2ray`, `clash-verge/v2.4.7`, `Shadowrocket/3131 CFNetwork/3860.500.112 Darwin/25.4.0 iPhone16,2` 等(注意要换成最新的, 可能机场会判断版本区分协议).

>我一般是 https://webhook.site 拿到一个地址 然后在 客户端 里当订阅加一下. 然后回网页上看 User-Agent, 这样能知道最新的客户端的 User-Agent.

⚠️ 订阅链接尽量用通用链接或会下发协议的链接
比如你已经知道小学生机场主不给 Loon 下发支持的协议了, 你就别用机场后台的 Loon 专用链接...

- `noCache`

禁用缓存

- `timeout`

拉取订阅请求超时, 单位 `ms`

- `age-secret-key` 配置 age 解密私钥

age 加密解密功能 可查看 https://telegram.me/zhetengsha/5876

截图参考:

<img width="338" height="316" alt="image" src="https://github.com/user-attachments/assets/a6a32c9f-dbd1-4c5f-bce1-76e273a0b75e" />

