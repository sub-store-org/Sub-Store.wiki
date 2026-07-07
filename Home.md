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

## [安装](https://github.com/sub-store-org/Sub-Store/tree/master/config)

## [自建/Android 版如何排查](https://t.me/zhetengsha/1278)

## [代理 App 版如何排查](https://t.me/zhetengsha/1068) 

## [本地节点/订阅怎么写](https://t.me/zhetengsha/824)

## [脚本使用说明](https://github.com/sub-store-org/Sub-Store/wiki/%E8%84%9A%E6%9C%AC%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

## [链接参数说明](https://github.com/sub-store-org/Sub-Store/wiki/%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E)

## [Loon 资源解析器说明](https://github.com/sub-store-org/Sub-Store/wiki/Loon-%E8%B5%84%E6%BA%90%E8%A7%A3%E6%9E%90%E5%99%A8%E8%AF%B4%E6%98%8E)

## [资源合集导航](https://t.me/zhetengsha/214)