# adblock-modules

个人维护的去广告代理模块集合（Surge 为主，Egern / Shadowrocket 可直接导入 sgmodule，Loon / Stash 可经 [Script-Hub](https://script-hub.nfdns.top) 转换）。

规则基于社区多个已验证实现交叉核对 + 实机抓包校准 + Android/iOS 官方包静态分析（含去广告插件的 hook 点逆向），每条规则注明来源与取舍依据。

## 模块列表

| 模块 | 平台 | 说明 | 一键安装 |
|---|---|---|---|
| 红果短剧 | Surge | **v1.5** 拦穿山甲 SDK（iOS/Android 双端点）/ 剧集贴片 / 开屏素材 / 埋点 / 电商推广，保正片与登录 | [Surge 安装](https://api.boxjs.app/surge/install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fqq2519157%2Fadblock-modules%2Fmain%2Fsurge%2FHongGuoDuanJu.sgmodule) |
| └ 详细文档 | — | 分层原理 / iOS 7.4.7 逆向实证 / 验证清单 / 回退开关 / 设计依据 | [docs/hongguo.md](docs/hongguo.md) |

## 使用注意

1. 模块 `[Rule]` 需排在主配置里更宽泛的直连规则（如 `snssdk.com / zijieapi.com` 整域 DIRECT）之前才会生效
2. 部分广告素材有本地缓存，装模块后需清除 App 缓存或重装 App 才完全生效
3. 遇到 App 打不开/功能异常，先看各模块文档里的「回退开关」一节
4. **能力边界**：红果自家 API 下发的开屏/插播/激励/feed 内嵌广告走白名单正片域且 MITM 不可用，**网络层结构性拦不住**；本模块拦的是第三方 SDK 域、素材 CDN、埋点与直播信令（让"决策为是"的广告拿不到物料）。要拦决策层只能用 dylib hook（TrollStore 类方案）

## 最近更新

- **v1.5 (2026-12-22)**：iOS 7.4.7 解密包实证——补穿山甲 iOS 真身域 `ad.zijieapi.com`（脚本信封 + MITM）、BDASDK 设置端点、广告预加载 `ib.snssdk.com`、电商裸域 + `growth.ecombdapi.com`、TNC bjlgy `snssdk` 后缀；逆向巨魔商店 Plus 包内 Honggo 1.6.4 的 16 项拦截 hook 点并写入文档。详见 [docs/hongguo.md](docs/hongguo.md)

## 致谢与来源

- [laincat/Rules](https://github.com/laincat/Rules) · [k6nfmm7dbr-commits/hongguo-lite](https://github.com/k6nfmm7dbr-commits/hongguo-lite) · [bluee1111/egern-hongguo-adblock](https://github.com/bluee1111/egern-hongguo-adblock) · [doovvip/sublink-worker2](https://github.com/doovvip/sublink-worker2) · [abclq/home-dns-adblock](https://github.com/abclq/home-dns-adblock) · [fmz200/wool_scripts](https://github.com/fmz200/wool_scripts)

## License

[MIT](LICENSE)
