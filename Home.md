## sub.store 域名说明

▎声明

⚠️ `sub.store` 其实只是模块脚本重写 MitM 使用的域名,并非我方持
有的公网域名

▎风险

若请求没进重写,数据将发往 `sub.store` 的公网服务
当然你可以使用映射 `sub.store` 到 `127.0.0.1` 等方式来防止意外访问公网的 `sub.store`
但是普通用户仍可能在切换/开关配置模块等操作后,有发往公网的 `sub.store` 的请求

1. 可能(仅仅是可能 不是暗示 `sub.store` 持有者会这么做) 会让 `sub.store` 跳转到一个假前端. 注意: 官方的前端是 `https://sub-store.vercel.app`.
2. 可能会获取到 `sub.store` 的用户数据

存在数据泄露的风险

▎方案

在群内听取了大家的建议, 暂时不更换为新域名(新域名的选择其实也挺蛋疼的. 需要有关联又短又不能被注册(至少短期之内不会)了)
仅发布本通告. 暂不修改.

一个示例
```
[Host]
sub.store = 127.0.0.1
```

## 安装

[代理 App 版](https://github.com/sub-store-org/Sub-Store/tree/master/config)

Android 版: [Magisk, KernelSU & APatch 模块](https://telegram.me/zhetengsha/1008), [SubCase: Android App 版](https://github.com/sionnx/SubCase), [Termux 版](https://telegram.me/e58695/205)

[Docker 版](https://hub.docker.com/r/xream/sub-store), [之前整理的一些搭建教程](https://xream.notion.site/Sub-Store-abe6a96944724dc6a36833d5c9ab7c87)

[Lucy 的小白教程](https://wiki.repcz.link/substore/install/)(感谢 Lucy 整理的教程, 非常详细. 但是最新的环境变量应总是以 [Docker 版](https://hub.docker.com/r/xream/sub-store) 为准)

## 排查

[自建/Android 版如何排查](https://telegram.me/zhetengsha/1278), [代理 App 版如何排查](https://telegram.me/zhetengsha/1068) 

## [本地节点/订阅怎么写](https://telegram.me/zhetengsha/824)

## [资源合集导航](https://telegram.me/zhetengsha/214)